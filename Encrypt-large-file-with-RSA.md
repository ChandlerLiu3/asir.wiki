> Create your key-pair:

    openssl req -x509 -nodes -newkey rsa:2048 -keyout private.pem -out public_nopass.pem

> Encrypt your larger file:

    openssl smime -encrypt -aes256 -in bigfile.tar -binary -outform DEM -out bigfile.tar.ssl public.pem

> Decrypt your file:

    openssl smime -decrypt -in bigfile.tar.ssl -binary -inform DEM -inkey privatekey.pem -out bigfile.tar