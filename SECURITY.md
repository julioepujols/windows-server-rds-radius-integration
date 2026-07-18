# Security Notes

Este repositorio representa un laboratorio académico aislado.

No publicar:

- Contraseñas de Active Directory.
- Shared secrets RADIUS.
- `enable secret` ni secretos de usuarios locales.
- Claves RSA privadas.
- Exportaciones NPS que contengan secretos.
- Certificados PFX con clave privada.

Las excepciones SSH para SHA-1, `ssh-rsa`, AES-CBC y HMAC-SHA1 son únicamente para interoperar con Cisco IOS 15.4 en el laboratorio. En producción deben utilizarse versiones y algoritmos actuales.
