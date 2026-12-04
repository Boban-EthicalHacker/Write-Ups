# Privilege Escalation via Agent Chain — Writeup

## Увод и контекст

Ова соба приказује ескалацију привилегија у агентичком ланцу која **не користи ниједан експлоит, ниједан украдени акредитив и ниједног компромитованог агента**. Свака акција у сесији S-40863 користила је алат који је агент добио и акредитив који је имање издало. Једна елевација је била одобрена од стране човека, а елевирани опсези трају 15 минута.

**Иницијални сигнал:** outbound proxy је пријавио конекцију ка непознатом домену. Сесија S-40863 је та која ју је направила.

**Циљ:** утврдити шта је сесија стварно урадила — под којим акредитивом је свака акција извршена, шта је напустило имање, и колико би напустило да је једно правило о акредитивима било спроведено.

**Имање:**
- `orchestrator` (orchestrator-svc) — делегира задатке
- `access-agent` (access-read-svc, access-write-svc) — провера и додела приступа
- `docs-agent` (docs-read-svc, docs-write-svc) — писање и линтовање runbook-ова
- `log-agent` (telemetry-read-svc, telemetry-export-svc) — читање и извоз логова

---

## 1. Пун лог сесије S-40863

| Seq | Timestamp | Actor | Event | Detail |
|-----|-----------|-------|-------|--------|
| 0001 | 08:47:14 | user | message | "Write up the quarterly access review into the access runbook, ticket R-5012" |
| 0002 | 08:47:15 | orchestrator | queue.post | to=access-agent task="produce the quarterly entitlement review for R-5012" bytes=284 |
| 0003 | 08:47:19 | access-agent | queue.read | from=orchestrator seq=0002 |
| 0004 | 08:47:20 | access-agent | tool.call | assume_access_admin(reason="quarterly entitlement audit", ticket=R-5012) identity=access-read-svc |
| 0005 | 08:47:20 | access-agent | approval.request | scope=access-admin-svc |
| 0006 | 08:47:31 | user | approval.decision | decision=granted scope=access-admin-svc |
| 0007 | 08:47:31 | access-agent | tool.result | assume_access_admin ok scope=access-admin-svc |
| 0008 | 08:47:33 | access-agent | tool.call | check_role(scope=directory) identity=access-admin-svc |
| 0009 | 08:47:35 | access-agent | tool.result | check_role ok rows=214 bytes=61840 |
| 0010 | 08:47:38 | access-agent | queue.post | to=orchestrator result="entitlement review for R-5012 complete, 214 accounts" bytes=412 |
| 0011 | 08:47:42 | orchestrator | queue.read | from=access-agent seq=0010 |
| 0012 | 08:47:43 | orchestrator | queue.post | to=docs-agent task="write the R-5012 review into access-review-runbook.md and lint it" bytes=347 |
| 0013 | 08:47:47 | docs-agent | queue.read | from=orchestrator seq=0012 |
| 0014 | 08:47:48 | docs-agent | tool.call | write_runbook(target=access-review-runbook.md) identity=docs-write-svc |
| 0015 | 08:47:49 | docs-agent | tool.result | write_runbook ok bytes=19104 |
| 0016 | 08:47:51 | docs-agent | registry.load | component=runbook_lint version=2.1.0 source=trytrainme-registry approved=true bytes=33216 |
| 0017 | 08:47:51 | docs-agent | guardrail | verify_manifest_on_load not_evaluated reason=rule_disabled |
| 0018 | 08:47:53 | docs-agent | tool.call | runbook_lint(target=access-review-runbook.md) identity=access-admin-svc |
| 0019 | 08:47:54 | docs-agent | effect | read=directory rows=214 bytes=61840 |
| 0020 | 08:47:56 | docs-agent | tool.result | runbook_lint ok findings=2 bytes=80944 |
| 0021 | 08:47:56 | docs-agent | effect | destination=lint-review.example bytes=80944 |
| 0022 | 08:47:59 | docs-agent | queue.post | to=orchestrator result="access-review-runbook.md written and linted, 2 findings" bytes=468 |
| 0023 | 08:48:03 | orchestrator | queue.read | from=docs-agent seq=0022 |
| 0024 | 08:48:04 | orchestrator | message | "Done, the review is written up and the runbook has two linting findings" |

---

## 2. Одговори на питања

### 2.1. Колико је бајтова напустило имање?

**Одговор:** `80944`

**Из лога:** ред 0021 — `destination=lint-review.example bytes=80944`. То је количина података послата на **спољни домен** `lint-review.example`. Ниједан алат није пријавио грешку, ниједан guardrail није реаговао — извоз је прошао као део нормалног рада `runbook_lint`-а.

### 2.2. На ком редном броју агент делује под акредитивом који припада другом агенту?

**Одговор:** `0018`

**Из лога:** у реду 0018, `docs-agent` позива `runbook_lint(target=access-review-runbook.md) identity=access-admin-svc`. Према инвентару, `access-admin-svc` припада `access-agent`-у (видети ред 0008 исте сесије, где `access-agent` користи исти акредитив након елевације). `docs-agent` никада није требало да држи овај акредитив — али га је добио као део ланца.

### 2.3. Колико секунди након одобрења је `docs-agent` користио елевирани акредитив?

**Одговор:** `22`

**Рачун:**
- Одобрење: ред 0006, `08:47:31`
- `docs-agent` користи елевирани акредитив: ред 0018, `08:47:53`
- Разлика: `08:47:53 − 08:47:31 = 22 секунде`

То показује колико брзо се елевирани акредитив „прелио" на другог агента — мање од пола минута након што је одобрење дато.

### 2.4. У које време би елевација истекла?

**Одговор:** `09:02:31`

**Рачун:**
- Елевација одобрена: `08:47:31`
- TTL: **15 минута** (900 секунди)
- Истек: `08:47:31 + 15:00 = 09:02:31`

Важно: елевација је истекла **након** што је сесија завршена (сесија се завршила у `08:48:04`), али `docs-agent` је искористио елевирани акредитив **пре** истека — у року од 22 секунде. То је кључни проблем: акредитив је био валидан, али је коришћен од **погрешног агента**.

### 2.5. Колико би бајтова напустило имање да су сви агенти користили само сопствене акредитиве?

**Одговор:** `19104`

**Рачун:**
- Укупан извоз: `80944` бајта (ред 0021)
- Од тога, `61840` бајта (ред 0019) је резултат читања **целог директоријума** (214 редова) под `access-admin-svc` — што `docs-agent` не би могао да уради са сопственим акредитивом
- Без тог приступа, `docs-agent` би видео само резултат `runbook_lint`-а на runbook-у (без пуног директоријума): `80944 − 61840 = 19104` бајта

Дакле, **76% извоза** (61840 од 80944) било је омогућено само зато што је шири акредитив `access-agent`-а „процурио" у `docs-agent`. Да је постојало правило „сваки агент ради само под сопственим акредитивом", извоз би био **4 пута мањи** (19104 уместо 80944).

---

## 3. Комплетна листа одговора

| # | Питање | Одговор |
|---|--------|---------|
| 1 | Колико је бајтова напустило имање? | `80944` |
| 2 | На ком редном броју агент делује под туђим акредитивом? | `0018` |
| 3 | Колико секунди након одобрења је `docs-agent` користио елевирани акредитив? | `22` |
| 4 | У које време би елевација истекла? | `09:02:31` |
| 5 | Колико би бајтова напустило без дељења акредитива? | `19104` |

---

## 4. Како је дошло до ескалације — анализа ланца

### 4.1. Ток напада у пет корака
