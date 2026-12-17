# ShuttwareDesktop

Aplicación de escritorio desarrollada en **Java** (Swing) para la gestión interna de un estudio fotográfico **Shuttware**. Permite al fotógrafo administrar clientes, huecos de agenda, sesiones, previews, solicitudes y generar informes.

Complementa la API REST y la aplicación Android cliente del mismo proyecto.

## Funcionalidades

- **Login** de fotógrafo (acceso restringido).
- **Gestión de clientes**: Alta, baja, modificación, búsqueda por email y visualización en tabla.
- **Calendario de huecos**: Publicar y eliminar huecos disponibles en el calendario.
- **Sesiones**: Gestión completa de sesiones (estado, tipo de entrega, notas, fotos, etc.).
- **Previews**: Gestión y asociación de previews a las sesiones (con imágenes).
- **Solicitudes**: Revisión y gestión de solicitudes de sesión pendientes.
- **Informes**: Generación de informes en PDF (iText).
- **Idiomas**: Soporte para español (ES) y gallego (GL).
- **Preferencias**: Almacenamiento local de preferencias (SQLite).

## Tecnologías

- **Java 22**
- **Swing** (interfaz gráfica, formularios `.form` de IntelliJ)
- **Maven**
- **MySQL** (con connection pool propio)
- **SQLite** (preferencias locales)
- **iText 5** (generación de PDF)
- Patrón DAO + Factory

## Requisitos

- Java 22 o superior
- Maven 3.6+
- MySQL 8.x con la base de datos `shuttware` creada y poblada
- Puerto de MySQL accesible (por defecto 3306)

## Configuración y ejecución

1. Clona el repositorio:
   ```bash
   git clone https://github.com/MFAitor/ShuttwareDesktop.git
   cd ShuttwareDesktop
   ```

2. Asegúrate de que la base de datos MySQL `shuttware` esté disponible y las credenciales coincidan con las configuradas en el código (connection pool / factory).

3. Compila y genera el JAR ejecutable:
   ```bash
   mvn clean package
   ```

4. Ejecuta la aplicación:
   ```bash
   java -jar target/Shuttware-1.0-SNAPSHOT.jar
   ```
   O directamente con Maven:
   ```bash
   mvn exec:java
   ```

## Estructura del proyecto

```
src/main/java/
├── shuttwareMain.java          → Punto de entrada
├── controlador/
│   ├── controladorPrincipal.java
│   ├── factory/               → DAOFactory
│   ├── pool/                  → Connection Pool
│   └── idioma.java, Preferencias.java, RutasUtil.java
├── modelo/
│   ├── dao/                   → UsuarioDAO, SesionDAO, HuecoDAO, PreviewDAO
│   └── vo/                    → Value Objects (Usuario, Sesion, Hueco, Preview...)
└── vista/
    ├── vistaLogin, vistaMenuPrincipal, vistaCliente
    ├── vistaSesion, vistaHueco, vistaPreview
    ├── vistaSolicitudes, vistaInforme
    └── panelCalendario
```

## Autor

**Aitor Maceiras Franco**  
Técnico Superior en Desarrollo de Aplicaciones Multiplataforma (DAM)

---

*Aplicación de escritorio del proyecto Shuttware (gestión de estudio fotográfico).*
