# 📝 ToDo List

Aplicación web para la **gestión completa de tareas**, que permite **crear, editar, modificar y eliminar** entradas.  
Implementa una arquitectura **cliente-servidor**, con **Angular** en el frontend y **Symfony** en el backend, comunicándose mediante **API REST**.  
Los datos se almacenan en una base de datos **MariaDB**.

---

## 🚀 Tecnologías utilizadas

### Frontend
- **Angular** (Framework principal)
- **TypeScript**
- **HTML5 / CSS3**

### Backend
- **Symfony (PHP 8)**
- **Doctrine ORM**
- **API REST**
- **Servidor local o remoto (Docker / XAMPP / WAMP)**

### Base de datos
- **MariaDB**

---

## 🔗 Endpoints principales (API REST)

| Método | Ruta                         | Descripción |
|---------|------------------------------|--------------|
| **GET** | `/tareas`                    | Listar todas las tareas |
| **POST** | `/nueva-tarea`              | Crear una nueva tarea |
| **PATCH** | `/editar-registro`         | Editar parcialmente una tarea |
| **GET** | `/leer-datos-registro`       | Obtener los datos de una tarea específica |
| **PUT** | `/modificar-id/{id}`         | Modificar completamente una tarea |
| **GET** | `/listar-tarea/{id}`         | Listar una tarea antes de eliminarla |
| **DELETE** | `/eliminar/{id}`          | Eliminar una tarea por ID |

---

## ⚙️ Funcionalidades principales

- 📋 **Listado de tareas** con estado (pendiente / completada)  
- ➕ **Creación de nuevas tareas** desde el formulario de Angular  
- ✏️ **Edición y actualización** de tareas existentes  
- ❌ **Eliminación** de tareas por ID  
- 🔄 **Comunicación cliente-servidor** mediante API REST  
- 💾 **Persistencia de datos** en MariaDB  

---

## 🧩 Arquitectura

Angular (Frontend) ⇄ Symfony API (Backend) ⇄ MariaDB (Base de datos)

👩‍💻 Autor

Fernanda Sarmiento

📄 Licencia

Este proyecto está disponible bajo la licencia MIT.

