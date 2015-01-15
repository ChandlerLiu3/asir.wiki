## Easy Steps with un-encrypted private
> Create your key-pair:

    openssl req -x509 -nodes -newkey rsa:2048 -keyout private.pem -out public_nopass.pem

-x509 is for self-signed, the public_nopass.pem is a self signed certificate without encryption.

> Encrypt your larger file:

    openssl smime -encrypt -aes256 -in bigfile.tar -binary -outform DEM -out bigfile.tar.ssl public.pem

> Decrypt your file:

    openssl smime -decrypt -in bigfile.tar.ssl -binary -inform DEM -inkey privatekey.pem -out bigfile.tar

## Encrypt the private key with a password

> encrypt

    openssl rsa -des3 -in un-encrypted.key -out encrypted.key

> decrypt

    openssl rsa -in encrypted.key -out decrypted.key