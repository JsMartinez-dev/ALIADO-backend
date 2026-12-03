<h1 align=center>
  ALIADO
  <img src="docs/media/app/android-icon-foreground.png"
       alt="Icono de ALIADO"  height="100"  align="center">
</h1>

**Plataforma piloto para contratar y gestionar servicios técnicos a domicilio en Santa Marta, Magdalena, Colombia.**

[![Portada de la demo de ALIADO con los recorridos de cliente y prestador](docs/media/demo/Aliado-miniatura-youtube.jpg)](https://www.youtube.com/watch?v=-2VfNl_Ds6M)

ALIADO conecta a personas que necesitan un servicio para el hogar con trabajadores independientes que lo prestan. El cliente puede publicar una solicitud, comparar propuestas y seguir el trabajo hasta su cierre. El prestador puede organizar su perfil y disponibilidad, encontrar oportunidades y llevar un historial de sus servicios. Un panel web permite al equipo de administración gestionar catálogos, atender reportes y moderar contenido.


[Ver la demo en YouTube](https://www.youtube.com/watch?v=-2VfNl_Ds6M) · [Alcance del piloto](#alcance-del-piloto) · [Arquitectura y stack](#arquitectura-y-stack) · [Ejecución local](#ejecución-local) · [Galería](#galería) · [Equipo](#equipo)

## Qué problema resuelve

La investigación del equipo identificó que muchos prestadores en Santa Marta coordinan su trabajo con llamadas, WhatsApp, redes sociales y agendas personales. Al repartir las solicitudes entre esos canales, es más fácil perder oportunidades, duplicar compromisos o quedarse sin un historial de lo acordado. Para el cliente, también resulta difícil comparar precios y disponibilidad o conocer la reputación de quien hará el trabajo. [Investigación y definición del problema](https://github.com/JsMartinez-dev/proyecto-diseno-ingenieria/blob/main/FASE-1-Empatizar/01-definicion-tecnica-del-problema.md)

## Cómo funciona

1. **El cliente publica una solicitud.** Indica qué necesita, la categoría, la zona y la urgencia. Puede guardar un borrador y adjuntar fotos opcionales.
2. **El prestador consulta oportunidades compatibles.** Configura categorías, zonas y disponibilidad en su perfil. Si la solicitud le interesa, envía una propuesta con fecha, hora y tarifa.
3. **El cliente compara y acepta una propuesta.** La aceptación crea el servicio contratado. El sistema aplica las reglas de privacidad al compartir la dirección exacta.
4. **Ambas partes hacen seguimiento.** Pueden consultar el historial y coordinar detalles con mensajes asociados al servicio. El prestador inicia el trabajo y lo marca como terminado.
5. **El cliente confirma el cierre.** Puede calificar el servicio y dejar una reseña. Los usuarios pueden reportar incidentes y aportar evidencias para revisión administrativa.

## Alcance del piloto

| Área | Funcionalidades | Especificaciones |
| --- | --- | --- |
| Acceso y privacidad | Registro, inicio de sesión y recuperación de acceso, perfil, visibilidad y solicitud de eliminación de cuenta. | SPEC-01 y 02 |
| Descubrimiento y solicitudes | Consulta de perfiles de prestadores, filtros, borradores, publicación y fotos. | SPEC-03 y 04 |
| Perfil y oportunidades | Perfil profesional, agenda, disponibilidad y compatibilidad por categoría, zona y disponibilidad declarada. | SPEC-05 y 06 |
| Propuestas y contratación | Envío y comparación de propuestas, aceptación, estados del servicio, mensajes vinculados e historial. | SPEC-07 y 08 |
| Notificaciones | Bandeja de avisos y soporte configurable para el piloto de notificaciones push en Android. | SPEC-09 |
| Confianza y reportes | Calificaciones, reseñas, verificación documental y reportes con evidencia. | SPEC-10 y 11 |
| Administración | Catálogos, revisión de reportes, moderación, controles de riesgo y auditoría. | SPEC-12 |
| Formalización y actividad | Ruta orientativa de formalización, preferencias, historial e indicadores. | SPEC-13 y 14 |

El backend reúne las capacidades de SPEC-01 a SPEC-14. La integración y las pruebas de la app móvil dependen de cada funcionalidad y del entorno. La ruta de formalización orienta al prestador sobre trámites. La vinculación institucional, el chat general, la integración con WhatsApp, el acompañamiento para el registro, el mapa, las insignias, los referidos, los idiomas adicionales y los pagos están previstos para etapas posteriores. [Especificaciones del backend](docs/specs/README.md) · [Estado de las funcionalidades móviles](https://github.com/EIVRAJAM/Aliado-front/blob/develop/docs/README.md)

## Arquitectura y stack

La aplicación móvil y el panel administrativo consumen la misma **API REST** bajo `/api/v1`. El backend es un **monolito modular** con capas de dominio, aplicación, infraestructura y presentación. Los módulos se comunican mediante interfaces o fachadas públicas. PostgreSQL conserva los datos del negocio y Flyway aplica las migraciones del esquema. El prototipo web académico se ejecuta de forma independiente con datos de ejemplo.

```mermaid
flowchart LR
    Movil["App móvil · Cliente y Prestador"] --> API["API REST · Spring Boot"]
    Panel["Panel web · Administración"] --> Proxy["Proxy del panel"]
    Proxy --> API
    API --> DB[("PostgreSQL")]
    API --> Archivos["Almacenamiento de archivos"]
    API -.-> Push["Firebase Cloud Messaging · Android"]
```

| Componente | Tecnologías y herramientas |
| --- | --- |
| App móvil | Expo SDK 58, React Native 0.88.1, React 19.3, TypeScript 6, React Navigation, Expo SecureStore y Expo Notifications. Proyectos nativos generados con Expo CNG. |
| API | Java 21, Spring Boot 4.1.2, Spring MVC, Spring Security, Bean Validation, Maven Wrapper y Springdoc OpenAPI con Swagger UI. |
| Persistencia | PostgreSQL 17 en Docker Compose, Spring Data JPA, Hibernate y Flyway. |
| Panel administrativo | HTML, CSS y JavaScript. Servidor local en Python y proxy para Vercel en Node.js. |
| Prototipo académico | React 18, TypeScript 5, Vite 5, Tailwind CSS 3 y Lucide. Guarda los ejemplos en el navegador. |
| Calidad | JUnit Jupiter, Spring Boot Test, H2, Testcontainers con PostgreSQL y comprobaciones de TypeScript y Expo Doctor. |
| Infraestructura | Docker, GitHub Actions, Azure Container Registry, Azure Container Apps y configuración de Vercel para el panel. |
| Recursos de la demo | Remotion para la miniatura. Python, Pillow y FFmpeg para la edición del video. |

### Reglas técnicas del piloto

- **Compatibilidad.** La API determina si una solicitud encaja con el prestador mediante una regla booleana. La visibilidad del perfil condiciona su aparición en los resultados.
- **Sesiones y acceso.** Spring Security aplica permisos por rol. Los tokens de sesión son opacos y revocables. La base de datos conserva el hash del token.
- **Privacidad.** Las vistas públicas limitan los campos que exponen. La dirección exacta se cifra con AES-256-GCM y se comparte según las reglas del servicio contratado.
- **Trazabilidad.** La API registra transiciones del servicio y acciones administrativas. Operaciones como crear solicitudes, crear propuestas o aceptar una propuesta admiten claves de idempotencia en los endpoints documentados.
- **Archivos y push.** El backend incluye almacenamiento local para adjuntos y un proveedor configurable para el piloto push. Firebase requiere credenciales y configuración habilitada en los entornos correspondientes.

[Convenciones del backend](AGENTS.md) · [Arquitectura móvil](https://github.com/EIVRAJAM/Aliado-front/blob/develop/docs/architecture/MOBILE_ARCHITECTURE.md) · [Modelo de datos](docs/database/modelo-logico-ALIADO.pdf) · [Contrato push](docs/contracts/f09-push-01.openapi.json)

## Componentes y repositorios

Los componentes se alojan en repositorios independientes. Los enlaces a grabaciones y archivos de presentación locales usan la estructura del espacio de trabajo completo.

| Carpeta en este espacio de trabajo | Contenido | Repositorio |
| --- | --- | --- |
| [`aliado-backend/`](README.md) | API, migraciones, pruebas, planes y contratos. | [ALIADO-backend](https://github.com/JsMartinez-dev/ALIADO-backend) |
| [`aliado-frontend/Aliado-front/`](https://github.com/EIVRAJAM/Aliado-front/blob/develop/README.md) | App móvil para cliente y prestador. | [Aliado-front](https://github.com/EIVRAJAM/Aliado-front) |
| [`aliado-admin/alidado-admin/`](https://github.com/SeumaRayo/alidado-admin/blob/main/README.md) | Panel, archivos estáticos y proxy. | [alidado-admin](https://github.com/SeumaRayo/alidado-admin) |
| [`proyecto_diseno/proyecto-diseno-ingenieria/`](https://github.com/JsMartinez-dev/proyecto-diseno-ingenieria/blob/main/README.md) | Investigación, Design Thinking, casos de uso y prototipo. | [proyecto-diseno-ingenieria](https://github.com/JsMartinez-dev/proyecto-diseno-ingenieria) |
| [`proyecto_diseno/prototipo/demo-exp_ing/`](https://github.com/SeumaRayo/demo-exp_ing/blob/main/README.md) | Copia independiente del prototipo para demostraciones académicas. | [demo-exp_ing](https://github.com/SeumaRayo/demo-exp_ing) |
| [`demos/`](../demos/) | Grabaciones, miniatura y materiales de edición. | |

## Ejecución local

Los comandos están escritos para **PowerShell 7** y parten de la carpeta indicada en cada sección. Para ejecutar la plataforma completa, inicia la API y el componente que quieras usar. Para explorar el flujo con datos de ejemplo, puedes iniciar directamente el prototipo académico.

### API y base de datos

Necesitas **JDK 21** y **Docker con Compose**. Desde `aliado-backend/`:

```powershell
docker compose up -d
$env:DATABASE_URL = "jdbc:postgresql://localhost:5433/aliado"
$env:DATABASE_USERNAME = "aliado"
$env:DATABASE_PASSWORD = "aliado"
$env:ALIADO_AES_KEY = [Convert]::ToBase64String(
    [System.Security.Cryptography.RandomNumberGenerator]::GetBytes(32)
)
.\mvnw.cmd spring-boot:run
```

Conserva el valor de `ALIADO_AES_KEY` de forma segura si vas a reutilizar una base con direcciones ya cifradas. Los valores de conexión de arriba corresponden al contenedor local de desarrollo. En macOS o Linux, usa `./mvnw` y exporta las mismas variables en tu shell.

| Variable | Uso |
| --- | --- |
| `DATABASE_URL`, `DATABASE_USERNAME` y `DATABASE_PASSWORD` | Conexión JDBC de PostgreSQL. Compose expone el puerto `5433` en el equipo. |
| `ALIADO_AES_KEY` | Clave de 32 bytes codificada en Base64 para cifrar direcciones. |
| `ALIADO_ADMIN_EMAIL` y `ALIADO_ADMIN_PASSWORD` | Configúralas antes de iniciar la API para crear la cuenta administrativa inicial. |
| `ALIADO_STORAGE_DIR` | Directorio para adjuntos. Valor predeterminado `./storage`. |
| `PORT` | Puerto HTTP del backend. Valor predeterminado `8080`. |

Con la API iniciada puedes abrir [Swagger UI](http://localhost:8080/swagger-ui.html) o consultar el [documento OpenAPI JSON](http://localhost:8080/api-docs). [Configuración de la API](src/main/resources/application.properties)

### App móvil

Requisitos: **Node.js 24.14.1**, **npm 11.11.0** y Android SDK para Android. Para desarrollar en iOS necesitas macOS y Xcode. Desde `aliado-frontend/Aliado-front/`:

```powershell
npm ci
Copy-Item .env.example .env
```

Configura `EXPO_PUBLIC_API_BASE_URL` en `.env` con el origen del backend. Para el emulador estándar de Android utiliza `http://10.0.2.2:8080`. Para un teléfono físico, usa una dirección del equipo accesible desde el teléfono. La app añade `/api/v1` a la URL. La plantilla también incluye ajustes para la versión de términos y el piloto push en Android. [Plantilla de entorno](https://github.com/EIVRAJAM/Aliado-front/blob/develop/.env.example)

```powershell
npm run android
# En macOS, para iOS: npm run ios
# Con el development build ya instalado: npm start
```

### Panel administrativo

Necesitas **Python 3**. Con la API local activa, desde `aliado-admin/alidado-admin/`:

```powershell
$env:ALIADO_API_ORIGIN = "http://127.0.0.1:8080"
python serve.py
```

Abre [el panel local](http://127.0.0.1:5173) e inicia sesión con una cuenta de rol `ADMINISTRADOR`. El servidor local reenvía las llamadas al backend configurado. Para Vercel, el proyecto usa `dist/` como salida estática y reenvía la API mediante `api/aliado.mjs`. [Guía del panel](https://github.com/SeumaRayo/alidado-admin/blob/main/README.md)

### Prototipo académico

Desde `proyecto_diseno/prototipo/demo-exp_ing/`, con Node.js 24:

```powershell
npm ci
npm run dev
```

Abre la dirección que muestra Vite. El prototipo permite recorrer las vistas de cliente, prestador y administrador con datos de ejemplo que se guardan en el navegador. [Guía del prototipo](https://github.com/SeumaRayo/demo-exp_ing/blob/main/README.md)

## Pruebas y despliegue

| Componente | Comandos de verificación |
| --- | --- |
| Backend | `.\mvnw.cmd test` para las pruebas Maven y `.\mvnw.cmd package` para generar el WAR. Las pruebas con Testcontainers requieren Docker. |
| App móvil | `npm run typecheck`, `npm run verify:config` y `npm run doctor`. |
| Prototipo académico | `npm run typecheck`, `npm run lint`, `npm test` y `npm run build`. |

El [workflow del backend](.github/workflows/maven.yml) incluye validación con Maven y trabajos para publicar la imagen en Azure Container Registry y desplegarla en Azure Container Apps. La [CI móvil](https://github.com/EIVRAJAM/Aliado-front/blob/develop/.github/workflows/ci.yml) comprueba dependencias, tipos y configuración de Expo. El [panel usa su configuración de Vercel](https://github.com/SeumaRayo/alidado-admin/blob/main/vercel.json).

## Galería

### App móvil y demostración

<p align="center">
  <img src="docs/media/demo/cliente.png" alt="Captura de la app móvil para cliente" width="260">
  <img src="docs/media/demo/prestador.png" alt="Captura de la app móvil para prestador" width="260">
</p>

[Demo editada](../demos/Aliado-demo-v2.mp4) · [Primer corte](../demos/Aliado-demo.mp4) · [Grabación del cliente](../demos/Demo-CLIENTE.mp4) · [Grabación del prestador](../demos/Demo-PRESTADOR.mp4) · [Cómo regenerar el video](../demos/edicion/README.md) · [Cómo regenerar la miniatura](../demos/miniatura/README.md)

### Imágenes de bienvenida

<p align="center">
  <img src="docs/media/app/onboarding/aliado1.jpg" alt="Imagen 1 de bienvenida de ALIADO" width="220">
  <img src="docs/media/app/onboarding/aliado2.jpg" alt="Imagen 2 de bienvenida de ALIADO" width="220">
  <img src="docs/media/app/onboarding/aliado3.jpg" alt="Imagen 3 de bienvenida de ALIADO" width="220">
</p>

### Identidad visual

<p align="center">
  <img src="docs/media/app/icon.png" alt="Icono de la app móvil" width="110">
  <img src="docs/media/app/android-icon-foreground.png" alt="Primer plano del icono adaptativo de Android" width="110">
  <img src="docs/media/app/android-icon-background.png" alt="Fondo del icono adaptativo de Android" width="110">
  <img src="docs/media/app/android-icon-monochrome.png" alt="Variante monocromática del icono de Android" width="110">
</p>

<p align="center">
  <img src="docs/media/prototipo/aliado-prototipo-funcional.svg" alt="Logo del prototipo de diseño" width="115">
  <img src="docs/media/prototipo/aliado-demo-academica.svg" alt="Logo de la demo académica" width="115">
</p>

### Gráficas de la investigación

<p align="center">
  <img src="docs/media/investigacion/grafica_distribucion_micronegocios.jpg" alt="Distribución de micronegocios" width="400">
  <img src="docs/media/investigacion/grafica_trabajadores_propios_2025.jpg" alt="Trabajadores por cuenta propia en 2025" width="400">
</p>

<p align="center">
  <img src="docs/media/investigacion/grafica_dispositivos_electronicos_2025.png.jpg" alt="Uso de dispositivos electrónicos en 2025" width="400">
  <img src="docs/media/investigacion/grafica_dispositivos_uso_celular.jpg" alt="Uso del teléfono celular" width="400">
</p>

<p align="center">
  <img src="docs/media/investigacion/grafica_trabajadores_propios.png" alt="Gráfica de trabajadores por cuenta propia" width="400">
  <img src="docs/media/investigacion/grafica_dispositivos_electronicos.png" alt="Gráfica de dispositivos electrónicos" width="400">
</p>

<p align="center">
  <img src="docs/media/investigacion/grafica_rut_empresas.png" alt="Registro Único Tributario en empresas" width="400">
  <img src="docs/media/investigacion/grafica_uso_servicio_internet.png" alt="Uso del servicio de internet" width="400">
</p>

### Diagramas de casos de uso

<details>
<summary>Acceso, cuenta y privacidad</summary>

![Acceso, cuenta y privacidad](docs/media/casos-de-uso/Caso-de-uso-1.drawio.png)

</details>

<details>
<summary>Descubrimiento y solicitudes del cliente</summary>

![Descubrimiento y solicitudes del cliente](docs/media/casos-de-uso/Caso-de-uso-2.drawio.png)

</details>

<details>
<summary>Perfil y oportunidades del prestador</summary>

![Perfil y oportunidades del prestador](docs/media/casos-de-uso/Caso-de-uso-3.drawio.png)

</details>

<details>
<summary>Propuestas, contratación y ciclo del servicio</summary>

![Propuestas, contratación y ciclo del servicio](docs/media/casos-de-uso/Caso-de-uso-4.drawio.png)

</details>

<details>
<summary>Confianza, reportes y administración</summary>

![Confianza, reportes y administración](docs/media/casos-de-uso/Caso-de-uso-5.drawio.png)

</details>

<details>
<summary>Formalización, notificaciones e historial</summary>

![Formalización, notificaciones e historial](docs/media/casos-de-uso/Caso-de-uso-6.drawio.png)

</details>

## Investigación y documentación

El proyecto sigue **Design Thinking**. La investigación incluyó análisis del contexto e identificación de necesidades de clientes y trabajadores independientes mediante entrevistas y mapas de empatía. Esos hallazgos se tradujeron en perfiles de usuario, historias, priorización MoSCoW y especificaciones para el piloto.

| Fase | Material |
| --- | --- |
| Empatizar | [Contexto, usuarios, entrevistas y mapas de empatía](https://github.com/JsMartinez-dev/proyecto-diseno-ingenieria/tree/main/FASE-1-Empatizar/) |
| Definir | [Perfiles de usuario y puntos de vista](https://github.com/JsMartinez-dev/proyecto-diseno-ingenieria/tree/main/FASE-2-Definir/) |
| Idear | [Historias de usuario y priorización MoSCoW](https://github.com/JsMartinez-dev/proyecto-diseno-ingenieria/tree/main/FASE-3-Idear/) |
| Prototipar | [Casos de uso, requisitos y prototipo web](https://github.com/JsMartinez-dev/proyecto-diseno-ingenieria/tree/main/FASE-4-Prototipar/) |
| Evaluar | [Material de evaluación](https://github.com/JsMartinez-dev/proyecto-diseno-ingenieria/tree/main/FASE-5-Evaluar/) |

- [Presentación académica](../proyecto_diseno/ALIADO_PRESENTACION.pdf) · [Guion de presentación](../proyecto_diseno/ALIADO_guion_plan_general.pdf)
- [Plan general de implementación](docs/plans/plan-general-ALIADO.md) · [Planes por módulo](docs/plans/README.md) · [Manual de base de datos](docs/database/manual-base-de-datos-aliado.md)
- [Documentación móvil](https://github.com/EIVRAJAM/Aliado-front/blob/develop/docs/README.md) · [Decisiones de arquitectura móvil](https://github.com/EIVRAJAM/Aliado-front/blob/develop/docs/adr/README.md) · [Flujo de ramas](https://github.com/EIVRAJAM/Aliado-front/blob/develop/docs/development/GITFLOW.md)
- [Ficha de Aliado para portafolio](../documentacion.md) · [Informe del proyecto](../ALIADO%20-%20plataforma%20para%20combatir%20la%20informalidad%20en%20santa%20marta.pdf)

## Equipo

| Integrante | GitHub |
| --- | --- |
| Juan Sebastian Martinez Uribe | [@JsMartinez-dev](https://github.com/JsMartinez-dev) |
| Abraham Ceballos Rodriguez | [@EIVRAJAM](https://github.com/EIVRAJAM) |
| Daniel de Jesús Florez Martinez |[@Dan52w](https://github.com/Dan52w) |
| Seuma Numtshen Rayo Sauna | [@SeumaRayo](https://github.com/SeumaRayo) |



## Cómo contribuir

Abre los cambios en el repositorio del componente correspondiente. Vincula el cambio con su especificación o caso de uso cuando aplique y ejecuta sus verificaciones antes de abrir el pull request. Si modificas la API, actualiza el contrato y comprueba el efecto para la app móvil y el panel. [Convenciones del backend](AGENTS.md) · [Flujo de trabajo móvil](https://github.com/EIVRAJAM/Aliado-front/blob/develop/docs/development/GITFLOW.md)
