# Fichly Local para Windows

Registro de jornada en un equipo compartido de Windows x64. La activación y los fichajes funcionan sin conexión. Se necesita un código de activación del proveedor.

**[Descargar Fichly Local y consultar todas las versiones](https://github.com/JiaqiJin/fichly-local-releases/releases)**

En la versión deseada, abre **Assets** y descarga **Fichly-Local-Setup-x64.exe**. Las versiones marcadas como **Pre-release** son pilotos para evaluación con datos ficticios. El instalador no lleva firma Authenticode.

## Actualizar

1. Guarda una copia de seguridad desde Administración → Informes.
2. Desde la versión 0.2.0, abre Administración → Configuración → Buscar actualizaciones. Si utilizas una versión anterior, descarga el instalador desde esta página.
3. Cierra Fichly y ejecuta el instalador con el mismo usuario de Windows. Comprueba los últimos registros antes de volver a utilizarlo.

## Comprobar una descarga manual

Cada versión incluye un archivo pequeño llamado **SHA256SUMS.txt**. Contiene la huella del instalador de esa versión. No es una licencia y no se instala. En PowerShell, desde la carpeta de descarga, ejecuta

    Get-FileHash .\Fichly-Local-Setup-x64.exe -Algorithm SHA256

Compara el resultado con el texto de la misma versión. Si difieren, no ejecutes el instalador. Esta comprobación indica si el archivo coincide con el publicado, sin autenticar por sí sola la identidad del editor.

Este repositorio solo distribuye instaladores y archivos de verificación. Evita publicar aquí información de empleados, copias de seguridad o códigos de activación.

[Powered by NexoFlux ↗](https://nexoflux.dev)
