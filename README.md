# Interfaz de chat (Handlebars)

Diseño de la interfaz de un chat, «ConversaLive», servida con Express y plantillas Handlebars.

> **English:** UI design for a chat application, "ConversaLive", rendered server-side with Express and Handlebars. It covers the layout (sidebar, conversation, composer), responsive behaviour and reduced-motion support. It is an interface exercise: there is no message backend yet.

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-000000?style=flat&logo=express&logoColor=white)
![Handlebars](https://img.shields.io/badge/Handlebars-f0772b?style=flat&logo=handlebarsdotjs&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

## Qué hace

- Muestra una pantalla de chat con barra lateral (marca, tarjeta de perfil y estado de la conexión), zona de conversación y caja de escritura.
- La plantilla recibe datos del servidor: el nombre del usuario y si es administrador o participante.
- La caja de escritura tiene contador de caracteres (límite de 2000), indicador de escritura y un estado vacío.
- Se adapta a pantallas medianas y pequeñas, y respeta `prefers-reduced-motion`.

El servidor solo renderiza la interfaz: todavía no envía ni recibe mensajes, y el estado de la conexión queda en «Esperando conexión».

## Estructura

```text
src/
├── index.js                      Servidor Express y configuración de Handlebars
├── util.js                       Ruta base del proyecto (__dirname)
└── views/
    ├── layouts/main.handlebars   Estructura HTML común
    └── index.handlebars          Interfaz del chat (estilos, marcado y script)
```

## Cómo correrlo

Necesita Node.js 20 o superior.

```bash
npm install
npm start        # node --watch src/index.js
```

Abra <http://localhost:3000>.

## Variables de entorno

No usa ninguna. El puerto (3000) está fijo en `src/index.js`.

## Contexto académico

Entrega de diseño de interfaz hecha en octubre de 2026 durante el estudio de motores de plantillas (Handlebars) en la Universidad de la Amazonia, Ingeniería de Sistemas. El servidor conserva la ruta de ejemplo de la clase; la ruta `/contact` no tiene vista asociada.

## Autor

**Yeison Rojas** · Ingeniería de Sistemas, Universidad de la Amazonia · [Portafolio](https://yeison.stream) · [LinkedIn](https://www.linkedin.com/in/yeison-rojas-mu%C3%B1oz-032ab2368/) · [GitHub](https://github.com/Yeison10-bot)
