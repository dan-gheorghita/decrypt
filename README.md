# decrypt.py

This script uses the `pypdf` library to decrypt an encrypted PDF file and save a decrypted copy. It reads `encrypted-pdf.pdf`, checks if the file is password-protected, and if so, decrypts it using the password `"my-secret-password"`. Then, it creates a new PDF writer that clones the reader's contents and writes the resulting decrypted PDF to `decrypted-pdf.pdf`.