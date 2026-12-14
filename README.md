# x360ce — versión propia (compatible con Visual C++ v14)

Copia propia de **Jocys.com X360 Controller Emulator (x360ce) 4.34.14.0**, la versión
mantenida del proyecto, publicada aquí para usarla en mis proyectos.

- Binario oficial, **sin modificar** (firma digital válida de Evaldas Jocys).
- Verificado en Windows 11 con **Microsoft Visual C++ v14 Redistributable**
  (x64 `14.51.36247` / x86 `14.44.35211`).
- La pestaña **Problemas** ya no exige la versión «2015-2019»: la 4.34 detecta el
  runtime por la clave oficial del registro.

## Descarga

[Última versión](https://github.com/wonk3210123-ship-it/x360ce/releases/latest):

| Archivo | Descripción |
|---|---|
| `x360ce.exe` | Aplicación portable (28.7 MB) |
| `x360ce.zip` | El mismo ejecutable comprimido (18.4 MB) |

SHA-256 en [SHA256SUMS.txt](SHA256SUMS.txt).

## El problema que corrige

x360ce 4.17.15.0 (2020) detectaba el redistribuible con esta expresión sobre el nombre
que aparece en «Aplicaciones instaladas»:

```
(?i)(Visual C\+\+).*(2015|2017|2019).*(Redistributable).*(x64)
```

El instalador actual registra el paquete como
`Microsoft Visual C++ v14 Redistributable (x64) - 14.51.36247`, que no contiene
`2015`, `2017` ni `2019`. Resultado: x360ce mostraba en rojo
*«Install Microsoft Visual C++ 2015-2019 Redistributable (x64)»* aunque el runtime
estuviera instalado.

Desde la 4.34 la detección usa la clave documentada por Microsoft:

```
HKLM\SOFTWARE\Microsoft\VisualStudio\14.0\VC\Runtimes\{x86|x64}
```

y acepta cualquier runtime 14.x (2015-2026), que son compatibles entre sí.

## Uso

1. Copia `x360ce.exe` a la carpeta del ejecutable del juego (o ejecútalo y añade el
   juego desde la aplicación).
2. Ejecútalo, configura el mando y guarda.
3. Cierra x360ce desde su propia ventana (así retira el mando virtual).
4. Inicia el juego.

> En juegos Source, el DLL suele ir en la subcarpeta `/Bin/` (lo carga
> `inputsystem.dll`).

Requisitos: Windows 10 o superior y los redistribuibles **x86 y x64** de Visual C++ v14:

- x86: <https://aka.ms/vc14/vc_redist.x86.exe>
- x64: <https://aka.ms/vc14/vc_redist.x64.exe>

## Origen y licencia

- Proyecto original: <https://github.com/x360ce/x360ce>
- Etiqueta: `4.34.0.0` — commit `f28890f8898fa9ca079c5ef22823276568a872f1`
- Release oficial: <https://github.com/x360ce/x360ce/releases/tag/4.34.0.0>
- Licencia: **GNU LGPL v3** (ver [LICENSE](LICENSE)). x360ce es © Jocys.com y
  colaboradores.

Este repositorio no modifica el binario; solo lo redistribuye con su documentación,
según los términos de la LGPL. Detalles en [NOTICE.md](NOTICE.md).
