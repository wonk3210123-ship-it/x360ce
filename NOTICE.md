# Aviso de procedencia

Este repositorio redistribuye el ejecutable oficial de **x360ce 4.34.14.0** sin
modificaciones.

| Elemento | Valor |
|---|---|
| Proyecto | Jocys.com X360 Controller Emulator (x360ce) |
| Versión | `4.34.14.0` (build 2026-12-11, 64-bit) |
| Repositorio original | <https://github.com/x360ce/x360ce> |
| Etiqueta | `4.34.0.0` |
| Commit | `f28890f8898fa9ca079c5ef22823276568a872f1` |
| Release oficial | <https://github.com/x360ce/x360ce/releases/tag/4.34.0.0> |
| Licencia | GNU LGPL v3 (`LICENSE`) |
| Autor | Evaldas Jocys / colaboradores de x360ce |

## Integridad del binario

El ejecutable se descargó del release oficial y no se ha alterado. Conserva la firma
Authenticode de Evaldas Jocys.

```
SHA-256 x360ce.exe
FE1795DCED0BE6B4FA274434180CE54F3B02DE7EFC08591A1887D3998AE4AC21

SHA-256 x360ce.zip
4D407CD3CA16E2B645CA6D1D2096D63C71501B70F31D20595811EA87C6ED973B
```

La comprobación de fecha y firma puede verse con:

```powershell
Get-AuthenticodeSignature .\x360ce.exe | Format-List Status, SignerCertificate
Get-FileHash .\x360ce.exe -Algorithm SHA256
```

## Cambios respecto al proyecto original

Ninguno en el código ni en el binario. La única diferencia es la documentación de
este repositorio, que explica la corrección de la detección del runtime de Visual C++
incluida en la versión 4.34.
