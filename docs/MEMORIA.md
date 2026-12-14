# Memoria del proyecto

## 2026-12-14

**Objetivo.** Tener una versión propia de x360ce en GitHub, utilizable en mis
proyectos y compatible con el Microsoft Visual C++ Redistributable actual.

**Diagnóstico.**

- El `x360ce.exe` 4.17.15.0 del escritorio abre bien, pero la pestaña
  *Problemas* marca en rojo «Install Microsoft Visual C++ 2015-2019
  Redistributable (x64)».
- La causa es la comprobación por nombre en «Aplicaciones instaladas»:
  `(?i)(Visual C\+\+).*(2015|2017|2019).*(Redistributable).*(x64)`.
  El paquete actual se llama `Microsoft Visual C++ v14 Redistributable (x64) -
  14.51.36247`, así que la expresión no coincide.
- El runtime sí está instalado: clave
  `HKLM\SOFTWARE\Microsoft\VisualStudio\14.0\VC\Runtimes\x64` con
  `Installed=1`, versión `v14.51.36247.00`.

**Decisión.** No parchear el binario de 2020 (rompería la firma y sería frágil).
Se usa la versión mantenida 4.34.14.0, que detecta el runtime por la clave oficial
y acepta cualquier 14.x. Se verificó que arranca y carga la interfaz en este equipo.

**Entrega.**

- Repositorio propio `x360ce` con README, aviso de procedencia, licencia LGPL v3,
  changelog y hashes.
- Release `v4.34.14.0` con `x360ce.exe` y `x360ce.zip` oficiales sin modificar.

**Pendiente.**

- Probar en el juego concreto donde se vaya a usar y guardar allí la configuración.
- Si se necesita una build propia en el futuro, instalar el toolchain del
  repositorio original (C++ v141 y .NET Framework/9 según la rama).

**Bugs nuevos/cerrados.**

- Cerrado: falso positivo de Visual C++ en x360ce 4.17.15.0 (se evita usando
  4.34.14.0).
