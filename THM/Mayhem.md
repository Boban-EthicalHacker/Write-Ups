# TryHackMe — Mayhem: Havoc C2 Traffic Forensics Write-up

## Objective

The goal of this exercise is to perform a forensic analysis of a captured network trace (`traffic.pcapng`) containing Havoc C2 command-and-control traffic. The analysis should identify the compromised user context, network details, attacker-issued commands, persistence mechanism, and accessed files. All findings must be derived independently from the evidence; final values should not be copied from this write-up.

## Lab Safety and Evidence Handling

All analysis should be performed on an isolated lab machine, not on the host operating system. The provided archive should be verified before extraction.

    md5sum evidence-1700022726858.zip
    unzip -l evidence-1700022726858.zip
    mkdir -p evidence
    unzip evidence-1700022726858.zip -d evidence
    find evidence -maxdepth 3 -type f -ls

Confirm that the archive MD5 matches the value published in the task description before proceeding. After extraction, locate `traffic.pcapng` and work from a dedicated analysis directory.

## Initial PCAP Inspection

Start with basic capture metadata and protocol hierarchy:

    capinfos traffic.pcapng
    tshark -r traffic.pcapng -q -z io,phs

List HTTP POST requests, because Havoc C2 commonly exchanges tasking and results over HTTP POST request/response pairs:

    tshark -r traffic.pcapng -Y 'http.request.method == "POST"' \
      -T fields -e frame.number -e tcp.stream -e http.request.uri | head -n 50

Export HTTP objects for offline inspection if needed:

    mkdir -p http_objects
    tshark -r traffic.pcapng --export-objects http,http_objects
    ls -la http_objects

The objective at this stage is to identify the Havoc C2 registration/beacon traffic and confirm the C2 endpoint and agent identifier.

## Havoc C2 Parser Setup

Clone the HavocC2-Forensics repository:

    git clone https://github.com/Immersive-Labs-Sec/HavocC2-Forensics.git
    cd HavocC2-Forensics
    ls -la
    cat README.md
    ls -la PacketCapture

The packet capture parser is located under `PacketCapture/havoc-pcap-parser.py`. It depends on `pyshark` and `pycryptodome`, and requires `tshark` 4.x.

Because `pyshark` 0.6 is not compatible with Python 3.14 in this environment (it relies on `asyncio` APIs that were removed in 3.14), create a Python 3.13 virtual environment instead of patching system packages:

    python3.13 -m venv venv313
    source venv313/bin/activate
    pip install pyshark pycryptodome

Verify the `tshark` version:

    tshark --version | head -n 1

The parser can then be run against the capture:

    python3 PacketCapture/havoc-pcap-parser.py --pcap ../traffic.pcapng --save ../decrypted.txt

The parser should detect the Havoc C2 session, identify the agent ID and magic bytes, and recover the AES key and IV from the registration traffic. Some request bodies may produce non-fatal parsing warnings; these do not prevent decryption.

## Handling Decrypted Output

The `--save` option creates a directory (despite the `.txt` extension) containing one `.bin` file per decrypted request/response. Each file follows the naming pattern:

- `*-request-<agent-id>.bin` — data sent from the agent to the server (command output returned by the target).
- `*-response-<agent-id>.bin` — tasking sent from the server to the agent (the attacker's commands, stored in a UTF-16LE structure).

Inspect the directory contents:

    cd ~/thm/Mayhem
    ls -la decrypted.txt
    cd decrypted.txt
    file *.bin
    ls -laS *.bin

Preview readable strings from each file:

    for f in *.bin; do echo "=== $f ==="; strings -n 4 "$f" | head -n 20; done

## Extracting Command Output (request files)

The agent's command output is generally UTF-8 or plain ASCII and can be searched with `strings` and `grep`. System enumeration output (operating system details, logged-in user, SID, network configuration) appears in the larger request files. Directory listings and file contents appear in the request files whose sizes correspond to the returned output.

Identify the file containing user identity information by searching for the well-known SID prefix used by Windows local accounts:

    grep -a -l "S-1-5-21" *.bin

Identify the file containing network configuration by searching for a link-local IPv6 address:

    grep -a -l "fe80::" *.bin

Identify files that contain CTF-style flags:

    grep -a -l "THM{" *.bin

Identify directory listing output:

    grep -a -l -i "Directory of" *.bin

Identify CSV or credentials-related output:

    grep -a -l -i "username,password" *.bin

For each candidate file, view the full readable content:

    strings -n 4 <candidate-file>.bin

Map each finding to the corresponding task question:

- The user SID appears in the output of an identity command (for example, `whoami /user`).
- The link-local IPv6 address appears in the output of `ipconfig`.
- A printed flag appears in the output of an `echo` command.
- A directory listing reveals the paths of files of interest.
- A CSV-like file content contains embedded data including the second flag.

## Extracting Attacker Commands (response files)

The response files contain the attacker's tasking. Each file begins with a small binary header followed by UTF-16LE-encoded strings: the process to launch, the command line, and a trailing integer. Because the content is UTF-16LE, `strings` alone will not show readable text; inspect the raw bytes:

    for f in *-response-*.bin; do echo "===== $f ====="; xxd "$f" | head -n 20; done

Alternatively, decode the UTF-16LE content directly:

    for f in *-response-*.bin; do echo "===== $f ====="; iconv -f UTF-16LE -t UTF-8 "$f" 2>/dev/null | strings -n 3; done

The response files reveal the sequence of commands issued by the attacker, including:

- Process enumeration and identity checks.
- Network configuration checks.
- Directory enumeration of user desktop locations.
- Reading the contents of a file of interest.
- Creating a new local user account.
- Adding the new account to the local administrators group.

From the account-creation command, extract the username and password arguments. From the group-membership command, confirm that the account was added to the administrators group. Together these represent the persistence mechanism.

## Mapping Findings to Task Questions

The answers to the task questions are obtained as follows:

1. User SID — from the request file containing the output of the identity command.
2. Link-local IPv6 address — from the request file containing the output of `ipconfig`.
3. Printed flag — from the request file containing the output of an `echo` command.
4. New account username and password — from the response files containing the `net user ... /add` and `net localgroup administrators ... /add` commands.
5. Full path of the important file — from the request file containing the directory listing that shows the file on the user's desktop.
6. Flag inside the file — from the request file containing the contents of the file identified in step 5.

Each answer should be recorded exactly as it appears in the decrypted output, preserving case, punctuation, and formatting. When the same value appears in multiple places, cross-check against the original PCAP and the raw decrypted bytes to confirm there is no transcription error.

## Cleanup and Notes

- The `decrypted.txt` directory and all extracted `.bin` files contain sensitive data from the exercise; remove them after the analysis is complete.
- The virtual environment `venv313` can be removed after use.
- If the parser is run again with a different output path, ensure the target path does not already exist as a file, because the parser attempts to create a directory at the given path.
- When comparing findings, note that Havoc C2 request/response naming in the parser output reflects the direction of data relative to the agent, not relative to the attacker. The agent's command output appears in `request` files, and the attacker's tasking appears in `response` files.
