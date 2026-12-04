# Mother's Secret (THMCSS Nostromo) — Writeup

## Увод и контекст

Ова соба је CTF изазов у коме истражујемо компромитовани бродски рачунар **MU-TH-UR 6000** (познат као **Mother**) на броду THMCSS Nostromo. Приступ је ограничен на улогу „Crew Member", али кроз анализу кода и експлоатацију рањивости долазимо до привилегија „Science Officer" и откривамо све скривене флагове.

**Креденцијали и приступ:**

- IP машине: `10.112.170.87`
- Веб интерфејс: `http://10.112.170.87`
- Потребно је преузети **Task Files** са платформе (`routes(2)-1694024181296.txt`) који садрже изворни код рута.

---

## 1. Анализа кода (SAST)

### 1.1. Структура рута

Из кода се види да постоје три руте:

| Рута | Метод | Шта ради |
|---|---|---|
| `/yaml` | POST | Чита `.yaml` фајл из `./public/`, враћа `yaml.load(data)` |
| `/api/nostromo` | POST | Чита фајл из `./public/`, поставља `isNostromoAuthenticate = true` |
| `/api/nostromo/mother` | POST | Чита фајл из `./mother/`, али само ако су обе променљиве `true` |

### 1.2. `yaml.js` — прва рута

```javascript
const isYaml = (filename) => filename.split(".").pop() === "yaml";

Router.post("/", (req, res) => {
  let file_path = req.body.file_path;
  const filePath = `./public/${file_path}`;

  if (!isYaml(filePath)) {
    res.status(500).json({ status: "error", message: "Not a YAML file path." });
    return;
  }

  fs.readFile(filePath, "utf8", (err, data) => {
    if (err) { ... }
    res.status(200).send(yaml.load(data));
    attachWebSocket().of("/yaml").emit("yaml", "YAML data has been processed.");
  });
});
