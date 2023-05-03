# Generalidades 
Nuestra aplicación fue desarrollada con estas herramientas:
* [React js](https://react.dev/) Librería para Javascript.
* [Redux](https://redux.js.org/) Metodología para manejo de estado global.
* [Firebase](https://firebase.google.com/?hl=es) Autenticación y base de datos.
* [React Icons](https://react-icons.github.io/react-icons/) Iconos.
* [Framer Motion](https://www.framer.com/motion/) Animación de rutas, componentes y svg.
* [Google Maps](https://developers.google.com/maps?hl=es-419) Mapa de geolocalización.
* [React Hook Form](https://react-hook-form.com/) Manejo de formularios.
* [React Router Dom](https://reactrouter.com/en/main) Navegación entre rutas.
* [Sweet Alert](https://sweetalert2.github.io/) Alertas.
* [Tostify js](https://apvarun.github.io/toastify-js/) Notificaciones.

# Funcionalidades 
## Autenticación.
Los usuarios encontrarán formas de autenticarse cómo crear una cuenta con correo y contraseña o ingresar con su cuenta de google, ambas respaldadas por la autenticación de firebase y una colección de usuarios en firestore la cual se actualiza según la interacción del usuario.
## Navegación.
### Menu: En la parte inferior se encuentra un menu el cual usa un outlet para navegar entre las diferentes vistas de la aplicación.
### Home: la página inicial cuenta con cards a las cuales se puede acceder en el botón de reservar ahora, el cual redirecciona a una ruta donde se muestran todos los detalles de la card, estando allí podemos acceder al flujo de reserva continuando con la navegación de diferentes rutas donde elegimos diferentes boletas, y completamos información que se requiere para realizar la reserva.
### Agenda: Una vez realizada la reserva se redirecciona a la ruta dónde vamos a ver plasmadas en el tiempo todas las reservas echas por tu usuario, donde podremos ver más detalles de tu reserva y un código qr con el cuál puedes verificar los detalles de la obra a la que quieres acceder.
### Favoritos: En cada card puedes encontrar un icono de corazón con el cuál podrás los eventos de tu interés y guardarlos en tu sección de favoritos la cuál quedará vinculada con la cuenta de la autenticación en el inicio.

