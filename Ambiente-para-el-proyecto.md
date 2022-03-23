Hay varias herramientas que necesitarás para este curso. Aquí te daremos algunos tips o consejos respecto a cómo instalar y comenzar a utilizar las más importantes.

- [Ambiente a utilizar](#ambiente-a-utilizar)
- [Herramientas](#herramientas)
  - [Generalidades](#generalidades)
  - [Git](#git)
  - [Node.js](#nodejs)
  - [PostgreSQL](#postgresql)
    - [macOS](#macos)
  - [Buenos editores de texto gratuitos, de calidad y multiplataforma](#buenos-editores-de-texto-gratuitos-de-calidad-y-multiplataforma)
- [Comenzando el desarrollo](#comenzando-el-desarrollo)

# Ambiente a utilizar

En estricto rigor deberías poder usar cualquiera de los sistemas operativos más comunes: alguna distribución de Linux, macOS o ~~incluso~~ Windows. Sin embargo, por experiencia hemos visto un mejor soporte, tanto en facilidad de instalación como también en un mejor funcionamiento (sin errores "misteriosos") en Linux y macOS. Por ello, esta guía se enfocará en estos dos sistemas y te sugerimos fuertemente elegir alguno de ellos.

Si tienes Windows como tu sistema operativo tienes al menos tres opciones para utilizar alguna distribución de Linux:

* instalar Linux como el sistema operativo principal, reemplazando a Windows
* instalar Linux como sistema operativo secundario e incluir una selección de sistema al momento en que tu computador arranca
* utilizar una máquina virtual e instalar Linux en ella (bueno, bonito y ~~barato~~ gratis: [VirtualBox](https://www.virtualbox.org))

En cualquiera de esos casos, una muy buena opción de sistema operativo para partir es [Ubuntu](http://www.ubuntu.com).

Existe una última opción para quienes utilicen Windows, bajo lo que se conoce como Windows Subsystem for Linux. **No garantizamos que funcione libre de errores**. Sin embargo, pruebas preliminares parecen indicar que es posible desarrollar el proyecto con esta herramienta. [Puedes ver documentación al respecto aquí](Windows-Subsystem-for-Linux).

# Herramientas

## Generalidades

Tanto para Linux como para macOS, lo recomendable es instalar el software utilizando gestores de paquetes. Dependiendo de la distrubución de Linux que estés usando, puedes tener directamente disponible `apt-get`, `yum`, `portage`, etc. Y en el caso de macOS, aunque no viene ninguno pre-instalado, sin duda el más recomendable es [Homebrew](http://brew.sh). Los tips aquí se basarán principalmente en instalaciones con gestores de paquetes.

## Git

Es posible que venga instalado en tu macOS e incluso en algunas distribuciones de Linux. Pero si quieres asegurarte de tener la última versión (especialmente en macOS) deberías realizar una instalación de git (con `brew install git`, por ejemplo, en macOS).

Te recomendamos aprender a manejarte con los comandos [`git`](Git) y entender bien cómo funciona; pero a veces, especialmente para visualizar las ramas y relaciones entre *commits*, es útil contar con una interfaz gráfica. Tienes como buenas y gratuitas opciones:
* [el cliente oficial de Github](https://desktop.github.com) (sólo macOS y Windows)
* [Sourcetree](https://www.sourcetreeapp.com) (sólo macOS y Windows)
* [SmartGit](https://www.syntevo.com/smartgit/) (para Windows, macOs y Linux, pero sólo gratis para uso no comercial (que es el caso))
* [GitKraken](https://www.gitkraken.com) (Windows, macOs y Linux)

## Node.js

La versión de Node.js que usaremos este semestre es la 12.18.x (12.18.3 en el momento de escribir esta guía).

Si bien pueden simplemente [descargar Node.js](https://nodejs.org/en/download/) e instalarlo, o utilizar el package manager de su sistema operativo, les recomendamos usar [nvm](https://github.com/creationix/nvm). Ésta es una pequeña utilidad que les permite instalar múltiples versiones de Node.js, actualizarlas, eliminarlas, y usar una u otra dependiendo del momento (o proyecto). Disponible para Linux y macOS.

## PostgreSQL

Al igual que lo anterior, es recomendable instalar este motor de base de datos con el gestor de paquetes disponible en tu sistema.

### macOS

Para macOS, entonces, la recomendación es instalar PostgreSQL con `brew install postgresql`.

Otra recomendación adicional es realizar el setup de [Homebrew Cask](https://caskroom.github.io/) para luego instalar algo como [LaunchRocket](https://github.com/jimbojsb/launchrocket), que te permitirá realizar las operaciones de *start* y *stop* de la base de datos desde las *settings* del sistema.

## Buenos editores de texto gratuitos, de calidad y multiplataforma

- [Atom](https://atom.io/)
- [Visual Studio Code](https://code.visualstudio.com/download)

# Comenzando el desarrollo

Revisa [la sección correspondiente](Comenzando-el-desarrollo) para saber más sobre el *template* de proyecto que utilizaremos y algunos tips para que comiences a construir tu aplicación!
