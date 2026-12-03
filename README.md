# Spirify

**Plataforma web gratuita de streaming de música**

Proyecto integrador de la materia *Fundamentos de computación* (Grupo 1°B).

**Integrantes del equipo:** Esmeralda López · Luis Estrella · Juan Gamboa  
**Docente:** Ubaldo Narváez Montoya

---

## Tabla de contenido

1. [Introducción](#introducción)
2. [Descripción de la problemática](#descripción-de-la-problemática)
3. [Objetivo del proyecto](#objetivo-del-proyecto)
4. [Usuarios y necesidades](#usuarios-y-necesidades)
5. [Requerimientos funcionales](#requerimientos-funcionales)
6. [Requerimientos no funcionales](#requerimientos-no-funcionales)
7. [Alcance y limitaciones](#alcance-y-limitaciones)
8. [Descripción general de la solución](#descripción-general-de-la-solución)
9. [Organización de actividades y responsabilidades](#organización-de-actividades-y-responsabilidades)
10. [Tecnologías utilizadas](#tecnologías-utilizadas)
11. [Conclusión](#conclusión)

---

## Introducción

Spirify es una página web de streaming de música, similar en funcionamiento a plataformas como Spotify, pero **gratuita y accesible en línea desde el navegador**, sin suscripción ni instalación de aplicaciones. Este documento reúne la información de las etapas del proyecto: propuesta inicial (Actividad 09), análisis del problema y requerimientos (Actividad 11) y diseño y planificación (Actividad 12), y sirve como documentación de la versión final del proyecto integrador (Actividad 14).

## Descripción de la problemática

Las plataformas de streaming más populares limitan su servicio gratuito: incluyen anuncios frecuentes, restringen la selección de canciones, el salto entre temas o la calidad del audio, y reservan sus mejores funciones para quienes pagan una suscripción mensual. Para muchos estudiantes y jóvenes, ese costo representa una barrera. Además, quien no paga suele recurrir a descargas informales o a archivos dispersos en distintos dispositivos, sin una forma organizada de buscarlos, agruparlos o reproducirlos desde cualquier lugar.

## Objetivo del proyecto

### Objetivo general

Desarrollar Spirify, una página web gratuita de streaming de música que permita a los usuarios registrarse, explorar un catálogo, buscar y reproducir canciones en línea, y organizar su biblioteca mediante listas de reproducción y favoritos, a través de una interfaz intuitiva y un backend seguro y escalable.

### Objetivos específicos

- Implementar el registro, el inicio de sesión y el perfil de usuario.
- Diseñar el backend con una API y una base de datos para usuarios, canciones, artistas, álbumes, listas y favoritos.
- Desarrollar un reproductor web con transmisión de audio y controles completos.
- Incorporar búsqueda y exploración por artista, álbum y género.
- Permitir la creación y edición de listas de reproducción y la marca de favoritos.
- Diseñar una interfaz responsiva que funcione en computadora, tableta y celular.
- Documentar y probar el sistema usando control de versiones colaborativo (GitHub).

## Usuarios y necesidades

### Usuarios

| Tipo de usuario | Descripción | Necesidades principales |
|---|---|---|
| Oyente (usuario final) | Estudiantes, jóvenes y público general aficionado a la música, con conocimientos básicos de internet, que no desea pagar por un servicio de streaming. | Registrarse gratis, buscar y reproducir música en línea, crear listas y favoritos, interfaz fácil de usar. |
| Administrador | Integrante del equipo o persona encargada de mantener la plataforma. | Subir y gestionar canciones, artistas y álbumes; administrar usuarios; supervisar el sistema. |
| Docente / evaluador | Persona que revisa el avance y el cumplimiento de los requerimientos del proyecto. | Evidencia clara del funcionamiento, documentación y repositorio organizado. |

### Necesidades identificadas

- Escuchar música en línea de forma gratuita, sin suscripción y con las menores restricciones posibles.
- Acceder desde cualquier dispositivo con navegador y conexión a internet, sin instalar nada.
- Explorar un catálogo organizado por canciones, artistas, álbumes y géneros.
- Buscar rápidamente cualquier canción, artista o álbum.
- Crear listas de reproducción propias y guardar canciones favoritas.
- Contar con una cuenta personal que conserve la biblioteca y las preferencias en cualquier dispositivo.
- Disfrutar de una interfaz atractiva e intuitiva, similar a las plataformas que ya conocen.

## Requerimientos funcionales

> La columna **Estado** indica si la funcionalidad quedó implementada. **Completar antes de entregar** con: ✅ Implementada · ⚠️ Parcial · ⏳ Pendiente.

| ID | Requerimiento | Prioridad | Estado |
|---|---|---|---|
| RF-01 | El sistema permitirá registrarse de forma gratuita con nombre, correo y contraseña. | Alta | _completar_ |
| RF-02 | El sistema permitirá iniciar y cerrar sesión de forma segura. | Alta | _completar_ |
| RF-03 | El sistema mostrará una página de inicio con canciones, artistas y álbumes destacados. | Alta | _completar_ |
| RF-04 | El sistema reproducirá canciones en línea mediante streaming, sin necesidad de descargarlas. | Alta | _completar_ |
| RF-05 | El reproductor tendrá controles de reproducir, pausar, siguiente, anterior, volumen y barra de progreso. | Alta | _completar_ |
| RF-06 | El sistema permitirá buscar canciones, artistas y álbumes por nombre. | Alta | _completar_ |
| RF-07 | El sistema permitirá explorar el catálogo por género y por artista, con páginas de detalle de artista y álbum. | Media | _completar_ |
| RF-08 | El sistema permitirá crear, renombrar y eliminar listas de reproducción. | Alta | _completar_ |
| RF-09 | El sistema permitirá agregar y quitar canciones de una lista de reproducción. | Alta | _completar_ |
| RF-10 | El sistema permitirá marcar canciones como favoritas y consultar la biblioteca personal. | Media | _completar_ |
| RF-11 | El sistema ofrecerá cola de reproducción y modos aleatorio y repetición. | Media | _completar_ |
| RF-12 | El reproductor permanecerá visible y en funcionamiento mientras el usuario navega por la página. | **Alta** | _completar_ |
| RF-13 | El usuario podrá consultar y editar su perfil. | Baja | _completar_ |
| RF-14 | El administrador podrá agregar, editar y eliminar canciones, artistas y álbumes (incluye subir el archivo de audio y la portada, y registrar la licencia). | Alta | _completar_ |
| RF-15 | El administrador podrá gestionar las cuentas de usuario. | Baja | _completar_ |
| RF-16 | El sistema registrará el historial de reproducción del usuario y lo mostrará en su biblioteca. | Baja | _completar_ |

## Requerimientos no funcionales

| ID | Categoría | Requerimiento |
|---|---|---|
| RNF-01 | Costo | El servicio será gratuito para el usuario final, sin planes de pago ni suscripciones. |
| RNF-02 | Usabilidad | La interfaz será clara e intuitiva; un usuario nuevo deberá poder reproducir una canción en menos de un minuto sin instrucciones. |
| RNF-03 | Rendimiento | La reproducción deberá iniciar en menos de 3 segundos con una conexión estable y las búsquedas responder en menos de 2 segundos. |
| RNF-04 | Seguridad | Las contraseñas se almacenarán cifradas, las rutas privadas requerirán autenticación y la comunicación usará HTTPS (proporcionado por el servicio de alojamiento al desplegar). |
| RNF-05 | Compatibilidad | Funcionará en los navegadores modernos (Chrome, Firefox, Edge y Safari) y en distintos dispositivos mediante diseño responsivo. |
| RNF-06 | Disponibilidad | La página estará disponible en línea durante las demostraciones y evaluaciones del proyecto. |
| RNF-07 | Escalabilidad | La arquitectura permitirá aumentar usuarios y canciones, y agregar nuevas funciones sin rediseñar el sistema. |
| RNF-08 | Mantenibilidad | El código estará organizado por módulos, comentado y versionado en GitHub con commits descriptivos. |
| RNF-09 | Confiabilidad | El sistema manejará errores (canción no disponible, sesión expirada, pérdida de conexión) con mensajes claros. |
| RNF-10 | Legalidad | El catálogo usará música con licencia libre (por ejemplo, Creative Commons) o autorizada por sus artistas. |

## Alcance y limitaciones

### Alcance (qué incluye el proyecto)

- Página web de streaming de música gratuita y en línea.
- Registro, inicio de sesión y perfil de usuario.
- Catálogo de canciones, artistas y álbumes, con búsqueda y exploración por género.
- Reproductor web con controles, cola, modo aleatorio y repetición.
- Listas de reproducción y favoritos por usuario.
- Panel básico de administración del catálogo y los usuarios.
- Backend con API y base de datos, documentación y repositorio en GitHub.

### Fuera del alcance

- Aplicaciones móviles nativas (Android e iOS).
- Planes de pago, suscripciones o publicidad.
- Catálogo masivo de música comercial con derechos de autor.
- Recomendaciones personalizadas basadas en inteligencia artificial.
- Funciones sociales (seguir amigos, comentarios, chat).
- Reproducción sin conexión y descarga de canciones.
- Podcasts y videos.

### Limitaciones

- **Derechos de autor:** al ser gratuita y pública, la plataforma no puede ofrecer catálogo comercial sin licencia; se usa música libre o de prueba, por lo que el catálogo es reducido frente al de Spotify.
- **Tiempo:** el proyecto debe completarse dentro del periodo del curso.
- **Equipo:** lo desarrollan tres integrantes con conocimientos de nivel académico.
- **Recursos:** se usa alojamiento gratuito o de bajo costo, lo que limita el almacenamiento, el ancho de banda y el número de usuarios simultáneos.
- **Conectividad:** se requiere conexión a internet y la calidad del streaming depende de ella.

### Supuestos y restricciones

- Los usuarios cuentan con un dispositivo con navegador web, conexión a internet y salida de audio.
- El equipo trabaja de forma colaborativa en GitHub, con acceso de los tres integrantes.
- Los requerimientos pueden ajustarse en etapas posteriores previa validación con el docente.

## Descripción general de la solución

Spirify es una **aplicación web** con dos partes que se comunican mediante una API REST: un *frontend* (la página que ve el usuario) y un *backend* (servicios y base de datos que procesan la información).

### Cómo resuelve la problemática

Spirify ofrece todas sus funciones sin costo: cualquier persona se registra gratis, busca canciones en un catálogo, las escucha en línea mediante streaming y organiza su música en listas de reproducción y favoritos que se conservan en su cuenta. El catálogo se forma con música de licencia libre o autorizada por sus artistas, lo cual permite mantener el servicio gratuito sin infringir derechos de autor.

### Módulos principales

| Módulo | Función | Requerimientos |
|---|---|---|
| Autenticación y perfil | Registro, inicio y cierre de sesión, y consulta y edición del perfil. | RF-01, RF-02, RF-13 |
| Catálogo y búsqueda | Página de inicio con contenido destacado, búsqueda y exploración por género, artista y álbum. | RF-03, RF-06, RF-07 |
| Reproductor | Streaming de audio, controles, cola, aleatorio, repetición y reproducción continua al navegar. | RF-04, RF-05, RF-11, RF-12 |
| Biblioteca personal | Listas de reproducción, favoritos e historial reciente. | RF-08, RF-09, RF-10, RF-16 |
| Administración | Alta, edición y baja de canciones, artistas y álbumes, y gestión de cuentas. | RF-14, RF-15 |
| Datos y almacenamiento | API REST, base de datos relacional y almacenamiento de audio y portadas, con seguridad y despliegue. | RNF-03, RNF-04, RNF-06, RNF-07, RNF-08 |

### Interacción de los usuarios

El oyente se registra o inicia sesión y llega a la pantalla de inicio, donde busca una canción o explora por género, artista o álbum. Al seleccionar una canción, el reproductor ubicado en la parte inferior comienza a transmitirla y permanece activo mientras navega; desde ahí puede pausar, avanzar, ajustar el volumen, activar el modo aleatorio o la repetición, marcar la canción como favorita o agregarla a una lista. El administrador accede con una cuenta de rol especial y, además, gestiona canciones, artistas, álbumes y cuentas desde un panel.

### Modelo de datos (resumen)

Entidades principales: `USUARIO`, `ARTISTA`, `ALBUM`, `CANCION`, `LISTA`, `LISTA_CANCION`, `FAVORITO` y `REPRODUCCION`. Las contraseñas se guardan cifradas y cada canción almacena su licencia.

### Funcionalidades pendientes

> **Completar antes de entregar:** listar aquí las funcionalidades que quedaron pendientes o parciales y el motivo (por ejemplo, falta de tiempo).

- _completar_

## Organización de actividades y responsabilidades

### Prioridad de las actividades

- **Alta:** núcleo sin el cual la plataforma no funciona (registro, catálogo, streaming, reproductor, listas y administración).
- **Media:** mejoran la calidad o son necesarias para publicar el sistema (diseño responsivo, seguridad, despliegue, documentación).
- **Baja:** deseables pero no indispensables (perfil, gestión de cuentas, historial).

### Actividades planeadas

| ID | Actividad | Prioridad | Depende de | Responsable | Inicio | Fin |
|---|---|---|---|---|---|---|
| A1 | Modelo de datos y diseño de la API | Alta | — | Luis | 24 nov | 27 nov |
| A2 | Wireframes definitivos y guía de estilo | Alta | — | Esmeralda | 24 nov | 27 nov |
| A3 | Configuración del repositorio, ramas y entorno | Alta | — | Juan | 24 nov | 26 nov |
| A4 | API de registro, inicio de sesión y perfil | Alta | A1 | Luis | 30 nov | 4 dic |
| A5 | Páginas de registro, inicio de sesión e inicio | Alta | A2 | Esmeralda | 30 nov | 4 dic |
| A6 | Reproductor web: controles, cola, aleatorio y repetición | Alta | A2, A3 | Juan | 30 nov | 8 dic |
| A7 | API de catálogo y streaming de audio | Alta | A1, A4 | Luis | 7 dic | 11 dic |
| A8 | Búsqueda y exploración del catálogo | Alta | A5, A7 | Esmeralda | 7 dic | 11 dic |
| A9 | Listas de reproducción y favoritos (API e interfaz) | Alta | A4, A6, A7 | Juan | 9 dic | 14 dic |
| A10 | Panel de administración | Alta | A7 | Esmeralda | 11 dic | 15 dic |
| A11 | Diseño responsivo y ajustes visuales | Media | A8, A10 | Esmeralda | 14 dic | 16 dic |
| A12 | Seguridad y despliegue en línea con HTTPS | Media | A7, A9 | Luis | 15 dic | 17 dic |
| A13 | Pruebas funcionales e integración | Alta | A9, A10 | Juan | 15 dic | 17 dic |
| A14 | Perfil, gestión de cuentas e historial | Baja | A4 | Luis | 14 dic | 15 dic |
| A15 | Documentación y entrega final | Media | A12, A13 | Juan | 17 dic | 18 dic |

_Las fechas corresponden a 2026 y son estimadas._

### Responsabilidades de los integrantes

| Integrante | Actividades | Responsabilidad |
|---|---|---|
| **Luis Estrella** | A1, A4, A7, A12, A14 | Backend y base de datos: modelo de datos y API, registro e inicio de sesión, servicios de catálogo y streaming, seguridad, despliegue, gestión de cuentas e historial. |
| **Esmeralda López** | A2, A5, A8, A10, A11 | Diseño y pantallas: wireframes y guía de estilo, páginas de registro, inicio de sesión e inicio, búsqueda y exploración, panel de administración y diseño responsivo. |
| **Juan Gamboa** | A3, A6, A9, A13, A15 | Reproductor e integración: repositorio y ramas, reproductor con cola y modos, listas y favoritos, pruebas funcionales, documentación y entrega final. |

### Flujo de trabajo en Git

- `main`: rama principal (solo recibe cambios mediante Pull Request).
- `feature/esmeralda`, `feature/luis`, `feature/juan`: ramas individuales de cada integrante.
- Cada cambio se integra a `main` con un Pull Request revisado por al menos otro integrante.

## Tecnologías utilizadas

> **Completar con las tecnologías reales del proyecto.**

| Capa | Tecnología | Uso en el proyecto |
|---|---|---|
| Control de versiones | Git y GitHub | Repositorio, ramas individuales, commits y Pull Requests. |
| Backend | _completar_ | API REST, autenticación y streaming de audio. |
| Base de datos | _completar_ | Usuarios, canciones, artistas, álbumes, listas y favoritos. |
| Frontend | _completar_ | Páginas, reproductor y panel de administración. |
| Editor / herramientas | _completar_ | Desarrollo y pruebas. |

## Conclusión

Spirify propone una alternativa gratuita y en línea a las plataformas de streaming de pago. A lo largo del proyecto se definió el problema, se establecieron los requerimientos, se diseñó la solución y se planificó el trabajo entre los tres integrantes con un flujo colaborativo en GitHub (ramas individuales, commits y Pull Requests). _Completar con los resultados finales: qué funcionalidades se lograron, qué quedó pendiente y posibles mejoras._
