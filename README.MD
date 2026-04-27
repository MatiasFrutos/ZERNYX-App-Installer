# ZERNYX App Installer

Herramienta básica de escritorio para Windows creada por Matias Isaac Frutos Gonzalez a través de ZERNYX Studio Digital.

---

## ¿Qué es?

ZERNYX App Installer es una aplicación portable para Windows que permite instalar programas comunes y herramientas de desarrollo desde una interfaz simple.

La herramienta utiliza comandos de instalación mediante winget y, en algunos casos, comandos CMD/NPM para herramientas de desarrollo como Angular CLI, TypeScript o Nodemon.

---

## ¿Para qué sirve?

Sirve para preparar rápidamente una computadora nueva, formateada o recién instalada.

Está pensada para:

- Técnicos de soporte.
- Instalación de PCs nuevas.
- Mantenimiento informático.
- Pymes.
- Oficinas.
- Entornos de desarrollo.
- Uso técnico interno.
- Portfolio profesional.

---

## Funciones principales

- Lista de programas disponibles.
- Selección múltiple con casillas.
- Instalación de programas usando winget.
- Instalación de herramientas globales usando npm.
- Verificación de winget.
- Verificación de Node/NPM.
- Botón para seleccionar todos.
- Botón para limpiar selección.
- Botón para recargar lista.
- Botón para copiar comandos.
- Consola de instalación integrada.
- Registro de actividad en logs/install.log.

---

## Programas incluidos

La lista puede variar según el archivo de configuración, pero esta versión puede incluir:

- Google Chrome.
- 7-Zip.
- VLC Media Player.
- Notepad++.
- Git.
- Visual Studio Code.
- Python 3.12.
- Node.js LTS.
- Java JDK 21.
- .NET SDK 8.
- PowerShell 7.
- Windows Terminal.
- Postman.
- Docker Desktop.
- DBeaver Community.
- pgAdmin 4.
- MySQL Workbench.
- HeidiSQL.
- LibreOffice.
- WinRAR.
- Microsoft Teams.
- Zoom.
- Adobe Acrobat Reader.
- Angular CLI.
- TypeScript.
- Nodemon.
- Live Server.
- http-server.

---

## Contenido de la carpeta

La versión portable puede tener una estructura similar a esta:

ZERNYX App Installer/
│
├── ZERNYX App Installer.exe
│
├── app/
│   ├── ZERNYX-App-Installer.jar
│   ├── ZERNYX App Installer.cfg
│   └── .jpackage.xml
│
├── runtime/
│   ├── bin/
│   ├── conf/
│   ├── legal/
│   ├── lib/
│   └── release
│
├── installers/
│   └── README.txt
│
└── logs/
    └── install.log

---

## Cómo ejecutar

Abrir la carpeta del programa y ejecutar:

ZERNYX App Installer.exe

No es necesario instalar Java en la computadora si esta versión fue generada con jpackage, porque incluye su propio runtime dentro de la carpeta runtime.

---

## Requisitos

Sistema recomendado:

- Windows 10.
- Windows 11.

Requisitos para instalar programas:

- Conexión a internet.
- winget disponible en Windows.
- Permisos suficientes para instalar software.
- Para herramientas NPM, tener Node.js y NPM instalados.

---

## Importante sobre winget

La herramienta depende de winget para instalar la mayoría de programas.

Si winget no está disponible, algunas instalaciones no funcionarán.

Para verificarlo manualmente, abrir PowerShell o CMD y ejecutar:

winget --version

Si winget no está instalado o no funciona, actualizar o instalar App Installer desde Microsoft Store.

---

## Importante sobre Node/NPM

Algunas herramientas de desarrollo se instalan mediante npm, por ejemplo:

- Angular CLI.
- TypeScript.
- Nodemon.
- Live Server.
- http-server.

Antes de instalar esas herramientas, instalar primero:

Node.js LTS

Luego verificar:

node --version
npm --version

---

## Orden recomendado de instalación

Para evitar errores, se recomienda instalar primero:

1. Git.
2. Visual Studio Code.
3. Python 3.12.
4. Node.js LTS.
5. Java JDK 21.
6. .NET SDK 8.

Después instalar herramientas globales:

1. Angular CLI.
2. TypeScript.
3. Nodemon.
4. Live Server.
5. http-server.

---

## Permisos de administrador

Algunos programas pueden requerir permisos de administrador.

Si una instalación falla por permisos, cerrar la aplicación y volver a abrirla con:

Clic derecho sobre ZERNYX App Installer.exe
Ejecutar como administrador

---

## Logs

La herramienta guarda registros en:

logs/install.log

Ese archivo sirve para revisar:

- Qué programas se intentaron instalar.
- Qué comandos se ejecutaron.
- Qué instalaciones finalizaron correctamente.
- Qué instalaciones tuvieron error.

---

## Errores comunes

### winget no se reconoce como comando

Verificar:

winget --version

Si no funciona, instalar o actualizar App Installer desde Microsoft Store.

---

### El paquete no se encuentra

Puede pasar si winget cambió el identificador del paquete o si la fuente está desactualizada.

Probar:

winget source update

Luego volver a intentar.

---

### El hash del instalador no coincide

Eso no es error de ZERNYX App Installer.

Significa que winget detectó una diferencia entre el archivo descargado y el hash esperado del manifiesto.

Por seguridad, winget bloquea la instalación.

En ese caso, se recomienda no instalar ese paquete desde winget hasta que el manifiesto sea corregido.

---

### Angular CLI no instala

Verificar primero:

node --version
npm --version

Si Node/NPM no existen, instalar primero Node.js LTS.

---

### El EXE no abre

Verificar que no falte la carpeta:

runtime/

También revisar que el archivo no esté bloqueado por Windows:

Clic derecho sobre el EXE
Propiedades
Desbloquear
Aplicar

---

## Seguridad

ZERNYX App Installer no modifica configuraciones críticas del sistema por sí mismo.

La herramienta ejecuta comandos de instalación definidos en su lista de programas.

Se recomienda revisar los programas seleccionados antes de iniciar la instalación.

---

## Recomendación de uso

Flujo recomendado:

1. Abrir ZERNYX App Installer.
2. Presionar Verificar winget.
3. Seleccionar programas base.
4. Instalar seleccionados.
5. Si se van a instalar herramientas NPM, instalar primero Node.js LTS.
6. Presionar Verificar Node/NPM.
7. Instalar Angular CLI, TypeScript u otras herramientas.
8. Revisar la consola y el archivo logs/install.log.

---

## Tipo de versión

Esta es una versión portable generada con jpackage.

No requiere instalación tradicional.

Para moverla a otra PC, copiar la carpeta completa:

ZERNYX App Installer/

No mover solo el EXE, porque necesita las carpetas app/ y runtime/.

---

## Créditos

Desarrollado por:

Matias Isaac Frutos Gonzalez

A través de:

ZERNYX Studio Digital

---

## Versión

Versión: 1.1.0

Tipo: Aplicación portable para Windows

Estado: MVP funcional

---

## Nota final

ZERNYX App Installer fue creado como una herramienta simple y práctica para acelerar la preparación de equipos Windows.

Su objetivo es reducir tareas repetitivas, centralizar instalaciones comunes y brindar una experiencia visual ordenada para soporte técnico o entornos de desarrollo.

============================================================
FIN DEL README
============================================================