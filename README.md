# SAKURA__POO
# 🌸 GlowUp — Sistema de Gestión Cosmética (Proyecto POO)

### Universidad — Ingeniería en Sistemas  
**Materia:** Programación Orientada a Objetos  
**Autores:** *Pablo Escudero e Isabela Hoyos*  
**Versión:** 1.0  
**Lenguaje:** Java SE 17  
**Base de datos:** MySQL 8.x  
**IDE recomendado:** IntelliJ IDEA / Eclipse IDE  

---

## 📘 Descripción general

**GlowUp** es una aplicación desarrollada en Java que modela el ecosistema de una empresa de cosméticos dirigida por la misteriosa **Cabrita Sakura**.  
El sistema representa tanto las **operaciones legales** (ventas, administración de productos y clientes) como las **actividades ocultas** de la compañía (registro de trabajadores esclavizados).

El proyecto aplica los **principios SOLID** y los **pilares de la Programación Orientada a Objetos (POO)**, con una arquitectura basada en capas:

- **Modelos (`model`)**: Entidades del dominio (Usuario, Cliente, Producto, Compra, etc.)  
- **Servicios (`service`)**: Lógica de negocio y reglas de aplicación  
- **Repositorios (`repository`)**: Acceso a datos y persistencia  
- **Configuración (`config`)**: Conexión con MySQL  
- **Aplicación (`app`)**: Punto de entrada (`GlowUpApp.java`) con interfaz Swing (JOptionPane)  

---

## 🧠 Características principales

### 🔹 Funcionalidades generales
- Registro y autenticación de usuarios (clientes, administradores, Sakura).  
- Alta y listado de productos.  
- Manejo de carrito de compras y registro de compras.  
- Historial de transacciones por cliente.  
- Módulo de administración (usuarios, contenido).  
- Módulo confidencial de la “Dueña” con gestión de trabajadores esclavizados.  

### 🔹 Roles soportados
| Rol | Descripción | Permisos |
|-----|--------------|----------|
| Cliente | Usuario regular | Comprar productos, ver historial |
| AdminContenido | Gestor de productos | Crear, modificar y eliminar productos |
| AdminUsuarios | Gestor de usuarios | Activar, suspender o eliminar cuentas |
| Dueña (Sakura) | Superusuario | Acceso total, gestión del registro secreto |

---

## 💻 Arquitectura del sistema

src/
├── org/com/glowup/
│ ├── app/
│ │ └── GlowUpApp.java # Clase principal (interfaz Swing / flujo principal)
│ ├── config/
│ │ └── DatabaseConfig.java # Configuración de conexión a MySQL
│ ├── model/
│ │ ├── Usuario.java
│ │ ├── Cliente.java
│ │ ├── Producto.java
│ │ ├── Compra.java
│ │ └── oculto/
│ │ └── RegistroEsclavos.java
│ ├── repository/
│ │ ├── IRepository.java
│ │ └── impl/
│ │ └── MySQLUserRepository.java
│ ├── service/
│ │ ├── UserService.java
│ │ └── CarritoService.java
│ ├── AdministradorContenido.java
│ └── AdministradorUsuario.java
└── resources/
└── config.properties (opcional)


---

## 🗄️ Configuración de la base de datos

### 1️⃣ Crear la base de datos en MySQL Workbench
```sql
CREATE DATABASE glowup;
USE glowup;

CREATE TABLE usuario (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    password VARCHAR(100),
    rol VARCHAR(50)
);

CREATE TABLE producto (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100),
    descripcion TEXT,
    precio DOUBLE,
    stock INT
);

CREATE TABLE compra (
    id INT AUTO_INCREMENT PRIMARY KEY,
    id_cliente INT,
    total DOUBLE,
    fecha DATE,
    FOREIGN KEY (id_cliente) REFERENCES usuario(id)
);

### 2️⃣ Configurar la conexión
En DatabaseConfig.java:
public class DatabaseConfig {
    private static final String URL = "jdbc:mysql://localhost:3306/glowup?useSSL=false&serverTimezone=UTC";
    private static final String USER = "root";
    private static final String PASSWORD = "tu_contraseña";

    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASSWORD);
    }
}

public class DatabaseConfig {
    private static final String URL = "jdbc:mysql://localhost:3306/glowup?useSSL=false&serverTimezone=UTC";
    private static final String USER = "root";
    private static final String PASSWORD = "tu_contraseña";

    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASSWORD);
    }
}
⚠️ Si cambias de PC o servidor, asegúrate de que la base glowup exista y las credenciales sean válidas.

🪟 Interfaz de usuario (Swing)

La aplicación utiliza ventanas emergentes con JOptionPane, reemplazando los menús de consola.

Flujo principal:

Menú inicial: Registrarse, Iniciar sesión o Salir

Según el rol del usuario, se muestran menús distintos:

Cliente → gestión de carrito y compras

Admin → gestión de productos o usuarios

Dueña → módulo secreto

Todo el programa opera mediante cuadros de diálogo visuales, sin usar consola.

| Principio                     | Aplicación                                                                                    |
| ----------------------------- | --------------------------------------------------------------------------------------------- |
| **S** (Single Responsibility) | Cada clase tiene una función específica (ej. `UserService` solo gestiona usuarios).           |
| **O** (Open/Closed)           | Clases abiertas a extensión pero cerradas a modificación (por ejemplo, agregar nuevos roles). |
| **L** (Liskov Substitution)   | `Cliente`, `Duena`, `Administrador` pueden usarse donde se espera un `Usuario`.               |
| **I** (Interface Segregation) | Repositorios y servicios implementan interfaces específicas.                                  |
| **D** (Dependency Inversion)  | Los servicios dependen de `IRepository`, no de implementaciones concretas.                    |

Ejecución

Abre el proyecto en tu IDE (Eclipse / IntelliJ).

Asegúrate de tener el MySQL Connector/J agregado al Build Path.

Crea la base de datos glowup y sus tablas (ver arriba).

Ejecuta la clase principal:

org.com.glowup.app.GlowUpApp


Usa la interfaz Swing (JOptionPane) para navegar entre menús y opciones.
