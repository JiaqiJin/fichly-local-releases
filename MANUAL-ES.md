# Manual de Fichly Local

Para la versión 0.5.2. Fichly funciona en un ordenador Windows de la tienda y cada persona ficha con su PIN. Para fichar no hace falta internet.

## 1. Dos ventanas

| Ventana            | Quién la usa | Para qué                                            |
| ------------------ | ------------ | --------------------------------------------------- |
| **Kiosco**         | La plantilla | Escribir el PIN y registrar entrada, pausa y salida |
| **Administración** | La empresa   | Añadir empleados, ver y exportar horas, ajustes     |

El kiosco se queda abierto. Para administrar, pulsa «Administración» y entra con tu correo y tu contraseña. Esa ventana se cierra sola tras 10 minutos sin uso, al bloquear Windows o cuando alguien usa el kiosco. Antes de alejarte del ordenador, pulsa «Volver al kiosco».

Para cerrar Fichly, pulsa la X de la ventana. Mientras esté cerrado no se puede fichar. Si activaste ocupar toda la pantalla, solo se cierra desde «Configuración → Este ordenador».

Fichly empieza en chino. En las pantallas de activación, registro e inicio de sesión, elige **中文**, **Español** o **English** arriba a la derecha; después, en el menú de tu cuenta, «Idioma». El idioma elegido en Administración se recuerda y pasa a ser el del kiosco. En el kiosco, cada persona puede cambiarlo solo para su turno.

## 2. Primera instalación

1. Ejecuta `Fichly-Local-Setup-x64.exe`. El instalador no lleva firma digital y Windows puede mostrar un aviso azul: comprueba que lo has descargado de la dirección que te dio tu proveedor y pulsa «Más información» → «Ejecutar de todas formas».
2. Copia el **número de instalación** y envíaselo a tu proveedor.
3. Pega el código de activación que te devuelva (empieza por `FL2-`) y pulsa «Activar».
4. Crea la cuenta de administración: nombre, correo y contraseña.
5. Escribe el nombre de la empresa y la dirección del centro de trabajo.
6. En «Inicio», sigue los «Primeros pasos»:
   1. «Añadir empleado» para cada persona.
   2. «Kioscos → PIN de la plantilla → Crear los que faltan». Cada PIN se muestra una sola vez: dáselo en ese momento a su dueño.
   3. «Kioscos → Conectar este ordenador». Desde entonces se puede fichar.

## 3. Tres cosas antes de empezar

Todas están en «Configuración». Mientras falte alguna de las dos primeras, «Inicio» te lo recordará.

1. **Copias** (Este ordenador): elige cualquier carpeta y pon una contraseña de al menos 12 caracteres. Si la carpeta está en este mismo ordenador y se estropea o lo roban, se pierden el registro y las copias. **Si olvidas esa contraseña, nadie podrá abrir las copias.**
2. **Código de recuperación** (Este ordenador → Crear código): escríbelo en papel y guárdalo donde la plantilla no lo vea. Es la única forma de entrar si olvidas tu contraseña.
3. **Documentos**: pon el NIF en «General», completa el contacto e imprime:
   - La información sobre datos personales: cada persona firma una copia antes de empezar a fichar.
   - La organización del registro: indica el convenio aplicable.
   - La hoja en papel: ten varias junto a la caja por si falla el ordenador.

   Pide a tu gestoría que los revise y que confirme si las pausas cuentan como tiempo de trabajo («Configuración → Tiempo de trabajo»).

## 4. Cómo ficha cada persona

1. Escribe tu PIN de seis cifras en el kiosco.
2. Pulsa «Empezar jornada», «Empezar pausa», «Terminar pausa» o «Terminar jornada».
3. Cuando veas la confirmación con la hora, ya puedes irte. La pantalla se cierra sola.

La primera vez, pulsa «Elegir mi PIN» y elige uno que solo conozcas tú: lo necesitarás para aceptar cambios en tus horas. No lo compartas ni fiches por otra persona.

**Si olvidaste terminar**, elige «Olvidé terminar» la próxima vez y escribe la hora real.

**Si hay un error**, abre «Correcciones» en el kiosco y escribe las horas y el motivo. El fichaje original no se borra y el cambio vale cuando la empresa lo acepta.

**Si olvidas el PIN o se bloquea**, espera a que termine el bloqueo o pide uno nuevo a la empresa.

## 5. El día a día de la empresa

- **Cada día**: mira en «Inicio» si hay algo pendiente, como una salida olvidada o una corrección por responder.
- **Corregir horas**: si la propones tú, la persona debe responder en el kiosco. Nunca uses su PIN para aceptar en su nombre.
- **Ausencias**: en la ficha de la persona, «Registrar ausencia». Solo el tipo, nunca datos médicos.
- **Cambiar un PIN**: «Kioscos → PIN de la plantilla → Cambiar PIN».
- **Alguien deja la empresa**: «Desactivar» en su ficha. El registro se conserva.
- **Exportar**: «Registro → Exportar», para la plantilla, la gestoría o la Inspección.
- **Visita de la Inspección de Trabajo**: muestra «Registro» en pantalla y entrega la exportación.

El registro se conserva al menos cuatro años.

## 6. Copias

- Con Fichly abierto, se hace una copia cada cuatro horas. Queda una por día del mes y otra por cada mes.
- Si «Inicio» avisa de que la copia no está al día, comprueba la carpeta de las copias y pulsa «Copiar ahora» en «Configuración → Este ordenador».
- Las copias pueden estar en cualquier carpeta. Si solo están en este ordenador, copia de vez en cuando los archivos a otro sitio, por ejemplo una memoria USB.
- La copia de cada día se sustituye el mismo día del mes siguiente. La de cada mes se conserva.
- Si cambias el lugar o la contraseña, las copias anteriores se quedan donde estaban y se abren con **la contraseña de entonces**. Guárdala.

## 7. Cambio o avería del ordenador

1. Instala Fichly en el ordenador nuevo. **No necesitas otro código de activación.**
2. En la primera pantalla, pulsa «Restaurar una copia de Fichly», escribe la contraseña de las copias y abre el archivo `.fichly` **más reciente**.
3. Entra con tu correo y la contraseña que tenías **cuando se hizo esa copia**.
4. Ve a «Kioscos» y conecta este ordenador.
5. Elige otra vez dónde guardar las copias y crea un código de recuperación nuevo.
6. Revisa empleados y PIN: lo que cambiaste después de la copia vuelve a estar como antes. Añade con «Correcciones» los fichajes posteriores.

Si Fichly avisa de que no puede leer el registro, pulsa «Restaurar una copia». El registro anterior no se borra: se aparta en otra carpeta.

## 8. Actualizar

1. Cuando nadie esté fichando, abre «Configuración → Este ordenador».
2. Comprueba que la carpeta de las copias está disponible (si es una memoria USB, conéctala).
3. Si hay una versión nueva, pulsa «Actualizar ahora». Fichly hace una copia, se instala y se vuelve a abrir.

Buscar versiones necesita internet, pero no envía datos de la tienda.

## 9. Dudas frecuentes

| Qué pasa                                   | Qué hacer                                                                                                            |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| He olvidado la contraseña                  | En la pantalla de entrada, usa el código de recuperación. Después recibirás otro: apúntalo.                          |
| También he perdido el código               | No se puede recuperar la contraseña. Por eso es tan importante guardarlo.                                            |
| El ordenador aún no está listo para fichar | «Administración → Kioscos → Conectar este ordenador».                                                                |
| La hora del ordenador está mal             | Corrige la hora de Windows y después los fichajes afectados. Fichly anota el cambio de reloj, pero no impide fichar. |
| No hay luz o el ordenador no funciona      | Usad la hoja en papel, firmada. Después pasa las horas con «Correcciones» y guarda la hoja cuatro años.              |
| Fichly no aparece al encender              | No arranca con Windows: abre el icono del escritorio.                                                                |
| Quiero usar el ordenador solo para fichar  | En «Este ordenador», activa la pantalla completa. No lo hagas si también es la caja.                                 |
| ¿Se borra el registro al desinstalar?      | No, pero haz antes una copia.                                                                                        |
