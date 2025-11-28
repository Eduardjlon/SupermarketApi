# Supermarket API – Spring Boot + PostgreSQL

API REST para la gestión de sucursales, productos, ventas y reportes.  
Construida con Spring Boot 3, Java 21, PostgreSQL y Maven.

## Características del Sistema
- Gestión de sucursales (Branches)
- Gestión de productos
- Registro de ventas con múltiples productos
- Reportes:
  - Ventas por sucursal
  - Productos más vendidos

Tecnologías principales:
- Spring Boot 3
- Spring Data JPA
- PostgreSQL 16
- Lombok
- Maven 3.9
- Java 21

## Requerimientos
| Componente | Versión |
|-----------|---------|
| Java JDK  | 21 |
| Maven     | 3.8+ (recomendado 3.9) |
| PostgreSQL | 15 o 16 |
| Docker (opcional) | Última versión |
| Postman | Opcional |

## Configuración de Base de Datos

### Opción A — PostgreSQL Local
```sql
CREATE DATABASE supermarket_db;
```

### Opción B — PostgreSQL con Docker (Configuración utilizada)
```bash
docker run --name postgres-supermarket   -e POSTGRES_PASSWORD=admin   -e POSTGRES_DB=supermarket_db   -p 5555:5432   -d postgres:16
```

## application.properties
```properties
spring.application.name=supermarket-api
spring.datasource.url=jdbc:postgresql://localhost:5555/supermarket_db
spring.datasource.username=postgres
spring.datasource.password=admin
spring.jpa.hibernate.ddl-auto=update
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.show-sql=true
server.port=9090
```

## Cómo ejecutar el proyecto

### Opción 1 — IntelliJ IDEA
1. Activar Lombok: Settings → Build → Compiler → Annotation Processors → Enable
2. Ejecutar SupermarketApiApplication

### Opción 2 — Terminal
```bash
mvn clean install
mvn spring-boot:run
```

## Endpoints Principales

### Branches
```
POST   /api/v1/branches/
GET    /api/v1/branches/
GET    /api/v1/branches/{id}
PUT    /api/v1/branches/{id}
DELETE /api/v1/branches/{id}
```

### Products
```
POST   /api/v1/products/
GET    /api/v1/products/
GET    /api/v1/products/{id}
PUT    /api/v1/products/{id}
DELETE /api/v1/products/{id}
```

### Sales
```
POST   /api/v1/sales/
GET    /api/v1/sales/
GET    /api/v1/sales/branch/{branchId}
```

### Reportes
```
GET /api/v1/reports/branch-sales?branch_id=1&start=2025-01-01&end=2025-12-31
GET /api/v1/reports/top-products?limit=5
```

## URLs de prueba
```
http://localhost:9090/api/v1/products/
http://localhost:9090/api/v1/branches/
http://localhost:9090/api/v1/sales/
http://localhost:9090/api/v1/sales/branch/1
http://localhost:9090/api/v1/reports/top-products?limit=5
```

## Script SQL
```sql
CREATE TABLE branches (
    branch_id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    address VARCHAR(200),
    phone VARCHAR(30),
    branch_code VARCHAR(50) UNIQUE NOT NULL
);

CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    category VARCHAR(100),
    price NUMERIC(10,2),
    barcode VARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE sales (
    sale_id SERIAL PRIMARY KEY,
    datetime TIMESTAMP,
    branch_id INTEGER REFERENCES branches(branch_id),
    total NUMERIC(10,2)
);

CREATE TABLE sale_details (
    sale_id INTEGER REFERENCES sales(sale_id),
    product_id INTEGER REFERENCES products(product_id),
    quantity INTEGER,
    unit_price NUMERIC(10,2),
    subtotal NUMERIC(10,2),
    PRIMARY KEY (sale_id, product_id)
);
```
