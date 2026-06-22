# Prompts utilizados — entrega de base de datos (LJQR)

## Prompt 1 — Diseño e implementación del esquema ATS

```
# Rol
Eres un Database Engineer senior especializado en PostgreSQL 18 y Prisma ORM, con experiencia en diseño de esquemas normalizados, indexación y migraciones versionadas para backends Node.js/TypeScript serverless.

# Objetivo
Convertir el ERD en Mermaid de un ATS (sistema de seguimiento de candidatos) a un esquema PostgreSQL correctamente normalizado e indexado, e implementarlo expandiendo el schema.prisma del proyecto actual mediante migraciones, sin romper el esquema ni los datos existentes.

# Contexto / entrada
- ERD en Mermaid (COMPANY, EMPLOYEE, POSITION, INTERVIEW_FLOW, INTERVIEW_STEP, INTERVIEW_TYPE, CANDIDATE, APPLICATION, INTERVIEW):
[PEGAR ERD MERMAID]
- schema.prisma actual del proyecto:
[PEGAR SCHEMA.PRISMA]
- Migraciones existentes y estructura del backend:
[PEGAR ARBOL /prisma/migrations Y RUTAS RELEVANTES]

# Instrucciones
1. Analiza primero el schema.prisma y las migraciones existentes; lista que entidades del ERD ya existen y cuales faltan. No dupliques modelos.
2. Mapea cada entidad y relacion del ERD a modelos Prisma respetando cardinalidades (||--o{, ||--||) y claves foraneas.
3. Aplica normalizacion hasta 3FN/BCNF: corrige dependencias transitivas (p. ej. company_description en POSITION depende de COMPANY) y extrae campos de baja cardinalidad (status, employment_type, role, result) a enums o tablas de catalogo. Documenta cada violacion y su resolucion.
4. Define indices justificados: B-tree en todas las FK; UNIQUE en email (CANDIDATE y EMPLOYEE); indices compuestos para patrones esperados (APPLICATION por position_id+status; INTERVIEW por application_id+interview_step_id). Si desnormalizas, usa JSONB+GIN, columnas GENERATED o vistas materializadas, nunca a mano.
5. Genera el script SQL DDL completo (CREATE TABLE + constraints + CREATE INDEX) equivalente al esquema, para verificacion en PGAdmin.
6. Genera la migracion con prisma migrate dev --name <nombre_descriptivo>. Debe ser aditiva (expand); si algun cambio es destructivo, aplica Expand-Contract en migraciones separadas.
7. Entrega seed de prueba y 3-4 consultas de ejemplo con joins (POSITION, APPLICATION, CANDIDATE, INTERVIEW) evitando N+1 (usa include/select en Prisma).
8. Incluye pasos de verificacion en PGAdmin: cadena de conexion, comprobar tablas/indices/constraints, insertar y consultar datos.

# Restricciones
- No uses prisma db push para cambios definitivos; usa migraciones versionadas.
- No elimines columnas ni tablas existentes sin Expand-Contract en migracion separada.
- No rompas las formas normales a mano por rendimiento; usa JSONB/GIN, columnas GENERATED o vistas materializadas.
- No uses $queryRawUnsafe, sql.raw ni concatenacion de strings; parametriza siempre.
- No uses any en TypeScript. No agregues dependencias ni servicios externos no solicitados.
- Si falta informacion del schema actual, marcalo como [SUPUESTO] y pidela antes de generar la migracion final.

# Formato de salida
1. Tabla: entidades del ERD ya existentes vs. nuevas a crear.
2. Tabla: violaciones de normalizacion detectadas + resolucion aplicada.
3. Script SQL DDL completo (tablas, constraints, indices).
4. schema.prisma actualizado (solo modelos nuevos/modificados, marcados).
5. Comandos de migracion Prisma a ejecutar, en orden.
6. Lista de indices creados con una linea de justificacion cada uno.
7. Seed de datos de ejemplo + 3-4 consultas de verificacion (SQL y equivalente Prisma).
8. Checklist de verificacion en PGAdmin.

ERD:

erDiagram
    COMPANY {
        int id PK
        string name
    }
    EMPLOYEE {
        int id PK
        int company_id FK
        string name
        string email
        string role
        boolean is_active
    }
    POSITION {
        int id PK
        int company_id FK
        int interview_flow_id FK
        string title
        text description
        string status
        boolean is_visible
        string location
        text job_description
        text requirements
        text responsibilities
        numeric salary_min
        numeric salary_max
        string employment_type
        text benefits
        text company_description
        date application_deadline
        string contact_info
    }
    INTERVIEW_FLOW {
        int id PK
        string description
    }
    INTERVIEW_STEP {
        int id PK
        int interview_flow_id FK
        int interview_type_id FK
        string name
        int order_index
    }
    INTERVIEW_TYPE {
        int id PK
        string name
        text description
    }
    CANDIDATE {
        int id PK
        string firstName
        string lastName
        string email
        string phone
        string address
    }
    APPLICATION {
        int id PK
        int position_id FK
        int candidate_id FK
        date application_date
        string status
        text notes
    }
    INTERVIEW {
        int id PK
        int application_id FK
        int interview_step_id FK
        int employee_id FK
        date interview_date
        string result
        int score
        text notes
    }

    COMPANY ||--o{ EMPLOYEE : employs
    COMPANY ||--o{ POSITION : offers
    POSITION ||--|| INTERVIEW_FLOW : assigns
    INTERVIEW_FLOW ||--o{ INTERVIEW_STEP : contains
    INTERVIEW_STEP ||--|| INTERVIEW_TYPE : uses
    POSITION ||--o{ APPLICATION : receives
    CANDIDATE ||--o{ APPLICATION : submits
    APPLICATION ||--o{ INTERVIEW : has
    INTERVIEW ||--|| INTERVIEW_STEP : consists_of
    EMPLOYEE ||--o{ INTERVIEW : conducts
```

## Prompt 2 — Continuación de sesión

```
Continue from where you left off.
```

(Retomó la implementación ya iniciada: aplicación de migraciones contra Postgres local, generación de cliente Prisma, seed y verificación de las consultas de ejemplo.)

## Prompt 3 — Entrega

```
/entrega-db
```

(Empaquetado de los cambios de base de datos ya realizados en una rama `db-LJQR` con commit selectivo, según el flujo del skill `entrega-db`.)
