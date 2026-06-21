issue cert:
```bash
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -keyout cert.key -out cert.crt -days 3650 -subj "/CN=123.123.123.123.nip.io" -addext "subjectAltName=DNS:123.123.123.123.nip.io,DNS:*.123.123.123.123.nip.io" -nodes
```

print sha:
```bash
openssl x509 -noout -fingerprint -sha256 -in cert.crt
```