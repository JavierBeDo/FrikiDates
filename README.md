# FrikiDates

App Android de citas para frikis. Proyecto de fin de curso del Grado Superior en Desarrollo de Aplicaciones Multiplataforma (DAM), desarrollado en equipo con un compañero de clase, con Kotlin y Firebase.

<table>
  <tr>
    <td align="center"><img src="docs/frikidates-tarjetas.jpg" alt="Pantalla de tarjetas de FrikiDates con el perfil de Ana" width="260"></td>
    <td align="center"><img src="docs/frikidates-chat.jpg" alt="Chat de FrikiDates con mensajes entre dos usuarios" width="260"></td>
  </tr>
  <tr>
    <td align="center">Tarjetas con compatibilidad</td>
    <td align="center">Chat entre matches</td>
  </tr>
</table>

Las capturas se hicieron con datos de demostración, ejecutando la app contra el Firebase Emulator Suite en local.

## Qué hace

- Registro e inicio de sesión con correo, con verificación del email (Firebase Auth).
- Perfil con fotos, fecha de nacimiento, género, preferencias de género y rango de edad, y un mínimo de 10 intereses.
- Tarjetas deslizables (me gusta, descartar y deshacer). Cuando dos personas se dan me gusta, se crea un match.
- Porcentaje de compatibilidad calculado con los intereses en común.
- Filtros por edad, género y distancia.
- Chat en tiempo real entre matches, con indicador de estado en línea.
- Notificaciones push con Firebase Cloud Messaging.
- La ubicación se guarda cifrada con AES.

## Tecnologías

- Kotlin, Android (minSdk 30, targetSdk 35).
- Firebase: Authentication, Cloud Firestore, Realtime Database, Cloud Storage y Cloud Messaging.
- Glide para las imágenes, [CardStackView](https://github.com/yuyakaido/CardStackView) para las tarjetas, Google Play Services Location, Material Components y Coroutines.

## Estructura

```
app/src/main/java/com/example/frikidates/
├── MainMenuActivity.kt        Pantalla de tarjetas
├── ChatsActivity.kt           Lista de chats
├── ChatConcretoActivity.kt    Conversación
├── PerfilActivity.kt          Perfil y preferencias
├── FirebaseRepository.kt      Acceso a Firebase (perfiles, swipes, matches, mensajes)
└── util/                      Cálculo de edad, distancia, compatibilidad y cifrado de ubicación
```

## Cómo ejecutarla

1. Clona el repositorio y ábrelo con Android Studio.
2. Crea un proyecto en [Firebase](https://console.firebase.google.com) y activa Authentication (correo), Firestore, Realtime Database, Storage y Cloud Messaging. Descarga tu `google-services.json` y colócalo en `app/`.
3. En Firestore crea la colección `interests`. Cada documento es un grupo de gustos: su id es el nombre del grupo y tiene un campo `name` con la lista de intereses (un array de strings). La pantalla de gustos lee de ahí y la app pide elegir al menos 10.
4. Ejecuta la app en un emulador o en un móvil con Android 11 o superior.

## Limitaciones conocidas

- **Fotos.** Los perfiles guardan sus fotos en Cloud Storage for Firebase, que desde 2026 exige el plan de pago Blaze. Sin él, las fotos no se suben ni se muestran.
- **Cifrado de la ubicación.** Usa AES, pero la clave se deriva de una cadena fija del código. Sirve como demostración, no como protección real. La mejora sería usar el Android Keystore.
- **Estado en línea.** El código para registrar la presencia existe, pero todavía no se ejecuta por un error en `BaseActivity`.
- **Notificaciones push.** La app recibe y muestra las notificaciones, pero el código que las envía no está en este repositorio.

## Autores

Proyecto realizado en equipo durante el Grado Superior en DAM:

- **Javier Beltrán Domínguez** — [GitHub](https://github.com/JavierBeDo) · [LinkedIn](https://www.linkedin.com/in/javier-beltr%C3%A1n-dom%C3%ADnguez-22a253258/) · [Portfolio](https://javierbedo.github.io)
- **Sergi Fernández Fernández** — [GitHub](https://github.com/SergiFD) · [LinkedIn](https://www.linkedin.com/in/sergi-fern%C3%A1ndez91/)
