TryHackMe – W1seGuy Writeup (flags redacted)

1. Download and inspect the source code
   - Download the provided Python source file.
   - The server generates a random 5-character alphanumeric key.
   - It XOR-encodes a flag with the repeating key and sends the result as hex.
   - The server then asks for the encryption key.
   - If the correct key is supplied, the server returns the second flag.

2. Understand the weakness
   - The key is only 5 characters long and uses a repeating-key XOR cipher.
   - The plaintext flag begins with the known prefix "THM{".
   - This allows a known-plaintext attack:
       ciphertext_byte XOR known_plaintext_byte = key_byte
   - The first four key bytes can be derived immediately from "THM{".
   - The fifth key character can be brute-forced over the alphanumeric alphabet.
   - For each candidate, decrypt the whole ciphertext and check that it:
       * starts with "THM{"
       * ends with "}"
       * contains only printable characters

3. Connect to the service
   nc <TARGET_IP> 1337
   The server prints:
   "This XOR encoded text has flag 1: <hex>"
   and then:
   "What is the encryption key?"

4. Automate the recovery
   Use a small Python script to connect, parse the hex, recover the key, and send it back.
   Example:

   #!/usr/bin/env python3
   import socket, string, re

   HOST = "<TARGET_IP>"
   PORT = 1337

   s = socket.create_connection((HOST, PORT))
   data = s.recv(4096).decode()
   print(data)

   hexstr = re.search(r'flag 1: ([0-9a-fA-F]+)', data).group(1)
   ct = bytes.fromhex(hexstr)

   known = b"THM{"
   partial = bytes(ct[i] ^ known[i] for i in range(4))

   alphabet = string.ascii_letters + string.digits
   key = None
   plaintext = None

   for ch in alphabet:
       k = partial + bytes([ord(ch)])
       p = bytes(ct[i] ^ k[i % 5] for i in range(len(ct)))
       try:
           text = p.decode()
       except UnicodeDecodeError:
           continue
       if text.startswith("THM{") and text.endswith("}") and all(32 <= b < 127 for b in p):
           key = k
           plaintext = text
           break

   print("Recovered key:", key.decode())
   print("First flag (redacted in this writeup):", plaintext)

   s.sendall(key + b"\n")
   response = s.recv(4096).decode()
   print(response)

5. Retrieve the flags
   - The decrypted plaintext is the first flag.
   - Sending the recovered key to the server returns the second and final flag.
   - Submit both flags in the TryHackMe answer fields.

6. Why the attack works
   Repeating-key XOR with a short key is insecure because known plaintext
   reveals portions of the key. Once the key is known, the entire ciphertext
   can be decrypted. The small key space also makes brute-forcing the remaining
   key characters trivial.

Note: Actual flag values are intentionally omitted from this writeup.
