# TaskFlow — Proyecto Intermodular 1º DAW

TaskFlow es una aplicación web de gestión de tareas y proyectos colaborativos, desarrollada como proyecto intermodular del primer curso del Ciclo Formativo de Grado Superior en Desarrollo de Aplicaciones Web (DAW). Este proyecto integra los conocimientos adquiridos a lo largo del curso en diversas asignaturas, combinando diseño web, programación del lado del cliente y del servidor, y gestión de bases de datos relacionales.

## 🎯 Objetivo del proyecto

El objetivo principal es desarrollar una plataforma funcional que permita a equipos de trabajo organizar sus tareas de forma visual e intuitiva. Los usuarios pueden registrarse, crear proyectos, asignar tareas a otros miembros del equipo, establecer fechas de vencimiento y hacer seguimiento del progreso mediante un tablero Kanban interactivo y un panel de métricas en tiempo real.

## 🛠️ Tecnologías utilizadas

El desarrollo de TaskFlow abarca tanto el frontend como el backend de la aplicación:

- **HTML5 y CSS3** para la estructura y el diseño visual de la interfaz, aplicando técnicas de diseño responsive para garantizar una experiencia de usuario óptima en cualquier dispositivo.
- **JavaScript** para la interactividad del lado del cliente, incluyendo la manipulación del DOM, validación de formularios y peticiones asíncronas.
- **PHP** como lenguaje de servidor, gestionando la lógica de negocio, la autenticación de usuarios y la comunicación con la base de datos.
- **MySQL** para el almacenamiento y gestión de toda la información de la aplicación, con un modelo relacional diseñado para soportar múltiples usuarios y proyectos simultáneos.

## ⚙️ Funcionalidades principales

- Registro e inicio de sesión con autenticación segura
- Gestión de proyectos: crear, editar y eliminar proyectos
- Tablero Kanban con columnas personalizables (pendiente, en progreso, completado)
- Sistema de roles: administrador, editor e invitado
- Panel de estadísticas con métricas de progreso del equipo
- Notificaciones de vencimiento y nuevas asignaciones
- Interfaz completamente responsive

## 📁 Estructura del proyecto

```
taskflow/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
├── php/
│   ├── conexion.php
│   ├── login.php
│   └── tareas.php
├── sql/
│   └── taskflow.sql
└── README.md
```

## 🚀 Instalación y uso

1. Clona el repositorio:
   ```bash
   git clone https://github.com/usuario/taskflow.git
   ```
2. Importa el archivo `sql/taskflow.sql` en tu servidor MySQL.
3. Configura los datos de conexión en `php/conexion.php`.
4. Despliega el proyecto en un servidor local como XAMPP o WAMP.
5. Accede desde el navegador en `http://localhost/taskflow`.

## 👨‍💻 Equipo de desarrollo

Proyecto desarrollado por alumnos de 1º DAW como parte del proyecto intermodular del curso, integrando los módulos de Programación, Bases de Datos, Lenguajes de Marcas y Sistemas Informáticos.

## 📄 Licencia

Este proyecto ha sido desarrollado con fines educativos en el marco del Ciclo Formativo de Grado Superior en Desarrollo de Aplicaciones Web.
