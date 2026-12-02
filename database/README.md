# Base de datos de WeatherNow

Estructura estándar de migrations y seeders (igual que el resto de los proyectos).

```
database/
├── migrations/   una migration por tabla
├── seeders/      un seeder por tabla con datos
└── migrar.cjs    ejecutor con historial (se genera al crear la base)
```

## Nomenclatura

- Migrations: `YYYY_MM_DD_NNNNNN_create_<tabla>_table.sql`
- Seeders: `YYYY_MM_DD_NNNNNN_<tabla>_seeder.sql`
- `NNNNNN` es la secuencia de orden. Las tablas padre van antes que las hijas (claves foráneas).
- Cada archivo hace una sola cosa: una tabla, o los datos de una tabla.
- Los triggers van en `create_<nombre>_trigger.sql` y se aplican después de los seeders.

Este proyecto todavía no tiene una base de datos creada, por eso las carpetas están vacías.
