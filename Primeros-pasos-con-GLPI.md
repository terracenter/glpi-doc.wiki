Todo lo que necesita saber para empezar con GLPI.
* General
  * Elegir un navegador
  * Cómo conectarse
  * Finalizar la sesión
* Comprender la interfaz
* Gestionar su contraseña
* Gestionar sus preferencias
  * Pestaña principal
  * Pestaña Personalización
  * Pestaña Vista personal
* Navegar por los módulos GLPI
  * Interfaces de usuario
  * Interfaz estándar
  * Interfaz simplificada
* Ver y gestionar registros
  * Personalizar la visualización
* Buscar información en GLPI
  * Realizar una búsqueda básica
  * Realizar una búsqueda multicriterio
  * Elementos en la papelera
  * Realizar una búsqueda avanzada
  * Exportar el resultado de una búsqueda
  * Vistas de búsqueda
  * Utilizar la vista de tabla
  * Realizar acciones masivas
  * Búsqueda rápida
* Búsquedas guardadas
  * Visualización de contadores
  * Configuración de alertas
* Administración de los controles de acceso
* Conclusión
  * Catálogo de plugins
  * Plataformas de debate
  * Socios del proyecto GLPI

## General
### Elija un navegador web
GLPI requiere el uso de un navegador web.

El funcionamiento óptimo de la aplicación se obtiene utilizando un navegador moderno que cumpla los estándares web.

Se admiten los siguientes navegadores web:

* Edge
* Firefox (incluidas las 2 últimas versiones ESR)
* Chrome

GLPI también funciona en móviles; por lo general, es compatible con las versiones móviles de los navegadores compatibles.

### Cómo conectarse
Abra su navegador y vaya a la página de inicio de GLPI (https://{glpi_address}/).

El acceso a todas las funciones de la aplicación requiere autenticación. Es posible que un usuario no autenticado pueda acceder a determinadas funciones si GLPI se ha configurado para permitirlo:
* Consulte las preguntas frecuentes,
* Abrir un ticket,
* ...

En función del perfil del usuario autenticado, se le mostrará la interfaz estándar o la interfaz simplificada.

### Finalizar la sesión
Para cerrar la sesión, haga clic en el botón Cerrar sesión situado en la parte superior derecha de la pantalla. Una vez cerrada la sesión, se le redirigirá a la página de inicio de sesión.

Comprender la interfaz
Dependiendo del perfil del usuario, algunos menús y contenidos pueden diferir, pero la lógica de la interfaz sigue siendo la misma.

La interfaz GLPI se compone de diferentes áreas que agrupan las funcionalidades de la aplicación según su naturaleza.

![Interfaz principal](https://glpi-user-documentation.readthedocs.io/fr/latest/_images/main-ui.png)

1. El menú de usuario te permite gestionar tus preferencias, acceder a la ayuda, cambiar el idioma actual, modificar tu perfil y entidad actuales y desconectarte.
1. El menú principal le permite navegar por los diferentes módulos.
1. El botón de inicio (home) le permite localizar el contexto de uso del área de trabajo principal.
1. El área de trabajo principal es el espacio privilegiado de interacción con la aplicación.
1. El cuadro de búsqueda permite realizar una búsqueda global en cualquier momento.

### Gestione su contraseña
El formulario de cambio de contraseña se encuentra en las [preferencias de usuario](https://glpi-user-documentation.readthedocs.io/fr/latest/first-steps/preferences.html).

Debe introducir y confirmar su contraseña antes de la validación. El administrador puede desactivar esta función, por lo que el área de cambio de contraseña no aparece en este caso.

En caso de que el usuario haya olvidado su contraseña, se le ofrece la posibilidad de restablecerla desde la página de inicio de sesión. El enlace sólo está presente si las notificaciones están activadas.

Sólo los usuarios con una dirección de correo electrónico definida en GLPI y que no se autentiquen a través de una fuente externa (LDAP, servidor de correo, etc.) pueden utilizar esta funcionalidad. Una vez realizada la solicitud de renovación mediante la introducción de su dirección de correo electrónico, el usuario recibe un correo electrónico en el que se le proporciona un enlace que le permite restablecer su contraseña.

Las contraseñas deben seguir la política de seguridad definida. A continuación, se realiza una comprobación en tiempo real de la contraseña introducida.
