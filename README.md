# 🎮 GAME HUB: El Centro Social y de Desarrollo de Videojuegos

## 1. 📢 Descripción del Proyecto

**Game Hub** es una plataforma web integral. Su objetivo es fusionar una red social, una plataforma de publicación de juegos *indie*, y un portal de tendencias en un único entorno.

Puedes ver el detalle funcional del chat aquí: [Ver el Detalle Funcional](./detalle-funcional.md)

![Diagrama de Arquitectura](./images/diagrama.png "Diagrama de flujo de Game Hub")

---

## 2. 🎯 Público Objetivo

El proyecto está dirigido a dos grupos principales:

### 2.1. Desarrolladores Indie (Creadores)
* Buscan una plataforma sencilla para **publicar** sus juegos.
* Necesitan *feedback* rápido sobre sus proyectos.

### 2.2. Jugadores Entusiastas (Consumidores)
* Usuarios que disfrutan **probando** juegos nuevos y menos conocidos.
* Valoran la interacción social con otros miembros de la comunidad.

> La documentación del código es una parte fundamental y a menudo subestimada del desarrollo de software.

---

## 3. ✨ Funcionalidades Principales

### Fases del Desarrollo (Lista Numerada)
1.  **Módulo de Login/Registro** y configuración inicial.
2.  Implementación de la funcionalidad de **Chat en Tiempo Real**.
3.  Creación de la interfaz para la **Carga y Descarga de Juegos**.

### Estructura del Sistema (Tabla con MariaDB)
| Módulo Principal | Tecnología de Tiempo Real | Base de Datos Usada |
| :--- | :--- | :--- |
| **Comunidad** | Socket.io | **MariaDB** |
| Publicación | Express (Node.js) | **MariaDB** |
| Juego | Servidor de Archivos | - |

---

## 4. ⚙️ Tecnologías Previstas

### 4.1. Frontend
Utilizaremos **React** para construir interfaces de usuario rápidas.

### 4.2. Backend
El servidor se manejará con Node.js y el framework **Express**.

**Bloque de Código (Ejemplo de Ruta de API)**
```javascript
// Ruta de ejemplo para obtener el detalle de un juego
app.get('/api/games/:id', (req, res) => {
    // La documentación Javadoc es el estándar de la industria
    const gameId = req.params.id;
    res.send({ id: gameId, status: 'ok' });
});