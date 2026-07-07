# TecnoFix

Sistema de gestión para talleres de reparación de electrodomésticos, desarrollado como API REST en ASP.NET Core con arquitectura en capas. Permite administrar clientes, técnicos, electrodomésticos, repuestos, reparaciones y garantías desde un panel web integrado.

## Características

- API REST completa con operaciones CRUD para cada entidad del dominio
- Panel web integrado (HTML + JavaScript) que consume la API para gestión visual
- Arquitectura en capas: separación clara entre dominio, acceso a datos y presentación
- Persistencia con Entity Framework Core y migraciones automáticas
- Documentación interactiva de la API con Swagger/OpenAPI
- CORS habilitado para permitir el consumo desde clientes externos

## Stack técnico

| Capa | Tecnología |
|---|---|
| Backend | ASP.NET Core (.NET 10) |
| ORM | Entity Framework Core 10 |
| Base de datos | SQL Server |
| Documentación de API | Swashbuckle / Swagger |
| Frontend | HTML, CSS, JavaScript |

## Arquitectura

El proyecto está organizado en tres capas independientes:

```
TecnoFix/
├── Reparaciones.Domain/          Entidades del negocio e interfaces de repositorio
│   ├── Core/                     Clases base compartidas (BaseEntity)
│   ├── Entities/                 Cliente, Tecnico, Electrodomestico, Repuesto, Reparacion, ReparacionRepuesto, Garantia
│   └── Interfaces/                Contratos de los repositorios
│
├── Reparaciones.Infrastructure/  Acceso a datos
│   ├── Context/                  DbContext de Entity Framework Core
│   ├── Migrations/                Historial de migraciones de la base de datos
│   └── Repositories/              Implementación del patrón Repository
│
└── Reparaciones.Server/          API REST y frontend
    ├── Controllers/               Endpoints REST por entidad
    ├── wwwroot/                    Panel web (HTML/JS) consumiendo la API
    └── Program.cs                  Configuración de servicios, EF Core, Swagger y CORS
```

Esta separación permite que la lógica de negocio no dependa de la base de datos ni del framework web, facilitando pruebas y mantenimiento a futuro.

## Entidades principales

- **Cliente**: datos de los clientes que solicitan reparaciones
- **Tecnico**: técnicos encargados de realizar las reparaciones
- **Electrodomestico**: equipos ingresados al taller
- **Repuesto**: inventario de piezas disponibles
- **Reparacion**: registro de cada orden de reparación
- **ReparacionRepuesto**: relación muchos a muchos entre reparaciones y repuestos utilizados
- **Garantia**: garantías asociadas a las reparaciones completadas

## Endpoints de la API

Cada entidad expone un controlador REST siguiendo el mismo patrón, por ejemplo para `Clientes`:

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/clientes` | Lista todos los clientes |
| GET | `/api/clientes/{id}` | Obtiene un cliente por ID |
| POST | `/api/clientes` | Crea un nuevo cliente |
| PUT | `/api/clientes/{id}` | Actualiza un cliente existente |
| DELETE | `/api/clientes/{id}` | Elimina un cliente |

El mismo patrón aplica para `Tecnicos`, `Electrodomesticos`, `Repuestos`, `Reparaciones` y `Garantias`.

## Requisitos previos

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- SQL Server (LocalDB, Express o cualquier instancia accesible)

## Licencia

Este proyecto está bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.
