# Book draft register · Registro de borradores

**Author / Autor:** Horacio Pérez Sánchez

## English

This repository keeps a dated record of book drafts. Books appear under a code name. Each version has its own folder:

- `libro.pdf.gpg`: the draft, encrypted (GPG, AES-256).
- `ficha.txt`: author, date and SHA-256 fingerprints.
- `*.ots`: [OpenTimestamps](https://opentimestamps.org/) proofs for the PDF and for `ficha.txt`.

**Did you receive a draft?** You can check that it is the registered one, without any password. Compute its fingerprint and compare it with the one in `ficha.txt`:

- Mac: `shasum -a 256 file.pdf`
- Linux: `sha256sum file.pdf`
- Windows: `certutil -hashfile file.pdf SHA256`

The proofs show that each file existed no later than the date of the stamp. The creation date in `ficha.txt` is the author's own statement.

## Español

Este repositorio guarda un registro con fecha de borradores de libros. Cada libro lleva un nombre en clave y cada versión tiene su carpeta:

- `libro.pdf.gpg`: el borrador, cifrado (GPG, AES-256).
- `ficha.txt`: autor, fecha y huellas SHA-256.
- `*.ots`: sellos de [OpenTimestamps](https://opentimestamps.org/) del PDF y de `ficha.txt`.

**¿Has recibido un borrador?** Puedes comprobar que es el registrado sin ninguna clave: calcula su huella con uno de los comandos de arriba y compárala con la de `ficha.txt`.

Los sellos demuestran que cada fichero existía, como tarde, en la fecha del sello. La fecha de creación de `ficha.txt` la declara el autor.
