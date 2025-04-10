## 📌 Propósito
`index.php` es la página de bienvenida de la aplicación web y la primera que ve el usuario al acceder al sitio. Su propósito es mostrar información básica sobre la aplicación y proporcionar accesos rápidos a otras secciones clave, como el login, registro, contacto, etc. Además, contiene un loader que se muestra brevemente antes de cargar todo el contenido de la página.

## ⚙️ Funcionalidades clave
Loader: Se muestra un loader durante unos segundos mientras se carga la página.

## Información general: 
Presenta un resumen de lo que ofrece la aplicación web, incluyendo características principales y cómo funciona.

## 🌄 Imágenes
<img src="https://github.com/Ballwictb/Finanzapp/blob/main/assets/wiki/index/index3.png" width="33%" />
<img src="https://github.com/Ballwictb/Finanzapp/blob/main/assets/wiki/index/index2.png" width="33%" />
<img src="https://github.com/Ballwictb/Finanzapp/blob/main/assets/wiki/index/index1.png" width="33%" />


## Accesos rápidos: 
Desde `index.php` se puede acceder a otras páginas importantes como:

* `login.php` - [Login_Wiki](https://github.com/Ballwictb/Finanzapp/wiki/login.php)

* `register.php` - [Register_Wiki](https://github.com/Ballwictb/Finanzapp/wiki/register.php)

* `contact.php` - [Contact_Wiki](https://github.com/Ballwictb/Finanzapp/wiki/contact.php)

* `about.php` - [About_Wiki](https://github.com/Ballwictb/Finanzapp/wiki/about.php)

* `cookies.php` - [Cookies_Wiki](https://github.com/Ballwictb/Finanzapp/wiki/cookies.php)

* `terms.php` - [Terms_Wiki](https://github.com/Ballwictb/Finanzapp/wiki/terms.php)


## Estructura común: 
Incluye `header.php` y `footer.php` para mantener una estructura uniforme en toda la aplicación.

## 🧩 Archivos relacionados
* `header.php`: Contiene la navegación principal, con enlaces a las secciones de características, cómo funciona, contacto, sobre nosotros, login y registro. También gestiona la visibilidad del menú móvil mediante `mobileMenu.php`.

* `footer.php`: Incluye información de copyright y enlaces a otras páginas, como `cookies.php` y `terms.php`.

* `mobileMenu.php`: Se muestra en dispositivos móviles y reemplaza el header estándar de escritorio.

## 💡 Detalles técnicos
* Loader: El loader se gestiona mediante JavaScript, con un tiempo de espera antes de mostrar el contenido principal de la página.

* Navegación: La navegación se adapta dependiendo del dispositivo. Si es móvil, se muestra mobileMenu.php, y si es escritorio, se usa header.php.

* Accesibilidad: La estructura de los enlaces y la disposición del contenido está optimizada para facilitar la navegación y mejorar la experiencia del usuario.

