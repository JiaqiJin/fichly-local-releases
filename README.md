# Fichly Local para Windows

Registro de jornada en un ordenador compartido de la tienda, con Windows x64. Cada persona ficha con su PIN. Para activar y fichar no hace falta internet. Necesitas un código de activación de tu proveedor.

**[Descargar la última versión](https://github.com/JiaqiJin/fichly-local-releases/releases/latest)**: en **Assets**, descarga **Fichly-Local-Setup-x64.exe**.

Manual: [español](MANUAL-ES.md) · [中文（店主，PDF）](Fichly-Local-manual-zh.pdf) · [中文（员工，PDF）](Fichly-Local-employees-zh.pdf)

El instalador no lleva firma Authenticode, así que Windows puede mostrar un aviso. Las versiones marcadas como **Pre-release** (0.3.3 y anteriores) son pilotos de otra aplicación: no las instales y no uses sus códigos `FL1-`.

## Actualizar

Abre Administración → Configuración → Este ordenador y pulsa «Actualizar ahora». Fichly guarda una copia antes de instalar.

## Comprobar la descarga

En PowerShell, desde la carpeta de descarga:

    Get-FileHash .\Fichly-Local-Setup-x64.exe -Algorithm SHA256

Compara el resultado con **SHA256SUMS.txt** de la misma versión. Si no coinciden, no ejecutes el instalador. Esta comprobación no demuestra por sí sola quién lo publicó.

Este repositorio solo distribuye instaladores y manuales. No publiques aquí datos de empleados, copias de seguridad ni códigos de activación.

[Powered by NexoFlux ↗](https://nexoflux.dev)
