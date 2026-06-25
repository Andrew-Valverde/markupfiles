# Bases de Datos Relacionales - Guía para Prueba de Grado

> Apuntes completos sobre el modelo relacional, normalización, llaves y conceptos clave para examen de grado en Bases de Datos.

---

## 1. ¿Qué es una Base de Datos Relacional?

Una **base de datos relacional (BDR)** es un conjunto de datos organizados en **tablas (relaciones)** que se vinculan entre sí mediante **llaves**. Fue propuesta por **Edgar F. Codd (1970)** y se gestiona con un **SGBD** (Sistema Gestor de Base de Datos) usando **SQL**.

**Características principales:**

- Los datos se almacenan en **tablas bidimensionales** (filas y columnas).
- Cada tabla representa una **entidad** del mundo real.
- Las relaciones entre tablas se establecen con **llaves primarias y foráneas**.
- Garantiza **integridad**, **consistencia** y **no redundancia** de los datos.
- Soporta las propiedades **ACID** (Atomicidad, Consistencia, Aislamiento, Durabilidad).

---

## 2. Partes (Componentes) de una Base de Datos Relacional

| Componente | Descripción |
|------------|-------------|
| **Tabla / Relación** | Estructura principal donde se almacenan los datos. Equivale a una entidad. |
| **Tupla / Fila / Registro** | Cada renglón de la tabla. Representa una instancia de la entidad. |
| **Atributo / Columna / Campo** | Cada propiedad o característica de la entidad. |
| **Dominio** | Conjunto de valores válidos que puede tomar un atributo (ej: enteros, fechas). |
| **Esquema** | Definición lógica de la tabla: nombre + atributos + tipos. Ej: `Cliente(id, nombre, email)`. |
| **Instancia** | Conjunto de datos almacenados en un momento específico. |
| **Grado** | Número de **columnas** de una relación. |
| **Cardinalidad** | Número de **filas** de una relación. |
| **Llave / Clave** | Atributo(s) que identifican unívocamente una tupla. |
| **Índice** | Estructura auxiliar que acelera las búsquedas. |
| **Vista (View)** | Tabla virtual basada en el resultado de una consulta. |
| **SGBD** | Software que administra la BD (MySQL, PostgreSQL, Oracle, SQL Server, MariaDB). |

### Estructura de una tabla

```
                     Atributos / Columnas
                     ↓        ↓        ↓
        ┌──────────┬─────────┬──────────┐
        │ id_cli   │ nombre  │ ciudad   │  ← Esquema
        ├──────────┼─────────┼──────────┤
Tupla → │ 1        │ Ana     │ Bogotá   │
Tupla → │ 2        │ Luis    │ Medellín │
Tupla → │ 3        │ María   │ Cali     │
        └──────────┴─────────┴──────────┘
        Grado = 3 columnas · Cardinalidad = 3 filas
```

---

## 3. Tipos de Llaves (Claves)

| Tipo de llave | Definición |
|---------------|------------|
| **Superllave (Superkey)** | Conjunto de uno o más atributos que identifican de forma única una tupla. |
| **Llave candidata** | Superllave **mínima** (no contiene atributos sobrantes). Pueden existir varias. |
| **Llave primaria (PK)** | Llave candidata **elegida** para identificar las tuplas. Única, no nula, no cambia. |
| **Llave alterna (alternate)** | Llave candidata que **no fue** elegida como primaria. |
| **Llave foránea (FK)** | Atributo que referencia la PK de **otra tabla** (o la misma). Crea la relación. |
| **Llave compuesta** | Llave formada por **dos o más atributos**. |
| **Llave subrogada (surrogate)** | Llave artificial generada por el sistema (ej: `id` autoincremental). |

### Reglas de la llave primaria (PK)

1. **Única** — no se repite en ninguna fila.
2. **No nula (NOT NULL)** — nunca puede ser vacía.
3. **Inmutable** — no debe cambiar con el tiempo.
4. **Mínima** — solo los atributos necesarios.

### Reglas de la llave foránea (FK)

- Su valor debe **existir** en la PK de la tabla referenciada (**integridad referencial**) o ser `NULL`.
- Acciones al borrar/actualizar el padre: `CASCADE`, `SET NULL`, `RESTRICT`, `NO ACTION`, `SET DEFAULT`.

### Ejemplo PK / FK

```sql
CREATE TABLE Cliente (
    id_cliente   INT PRIMARY KEY,
    nombre       VARCHAR(50) NOT NULL,
    email        VARCHAR(80) UNIQUE
);

CREATE TABLE Pedido (
    id_pedido    INT PRIMARY KEY,
    fecha        DATE,
    id_cliente   INT,
    FOREIGN KEY (id_cliente) REFERENCES Cliente(id_cliente)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
```

---

## 4. Reglas de Integridad

| Regla | Descripción |
|-------|-------------|
| **Integridad de entidad** | La PK no puede ser nula ni duplicada. |
| **Integridad referencial** | Toda FK debe coincidir con una PK existente o ser nula. |
| **Integridad de dominio** | Los valores deben pertenecer al dominio del atributo (tipos, rangos, `CHECK`). |
| **Integridad definida por el usuario** | Reglas de negocio específicas (`CHECK`, `TRIGGER`, `UNIQUE`). |

---

## 5. Modelo Entidad-Relación (MER) — Cardinalidad

| Cardinalidad | Símbolo | Ejemplo |
|--------------|---------|---------|
| **Uno a uno (1:1)** | `1 — 1` | Persona ↔ Pasaporte |
| **Uno a muchos (1:N)** | `1 — N` | Cliente → Pedidos |
| **Muchos a muchos (N:M)** | `N — M` | Estudiantes ↔ Materias (requiere tabla intermedia) |

> Las relaciones **N:M** se resuelven creando una **tabla intermedia (puente)** con dos FKs.

---

## 6. Normalización

La **normalización** es el proceso de organizar los datos en una BD para:

- Eliminar **redundancia** (datos duplicados).
- Evitar **anomalías** de inserción, actualización y eliminación.
- Mejorar la **integridad** de los datos.

Se aplica a través de **formas normales (FN)**, propuestas por **E. F. Codd** y **R. Boyce**.

### Anomalías que evita la normalización

- **Inserción:** no poder agregar datos por falta de otros.
- **Actualización:** tener que modificar el mismo dato en muchas filas.
- **Eliminación:** perder información al borrar una fila.

---

## 7. Pasos para Normalizar (Procedimiento)

1. **Identificar la entidad** y todos sus atributos.
2. **Definir la llave primaria** de la tabla.
3. **Aplicar 1FN** → eliminar grupos repetitivos y atributos multivaluados.
4. **Aplicar 2FN** → eliminar dependencias parciales (solo si la PK es compuesta).
5. **Aplicar 3FN** → eliminar dependencias transitivas.
6. **(Opcional) Aplicar BCNF, 4FN, 5FN** según el caso.
7. **Verificar** que no se pierda información y que las relaciones se reconstruyan con `JOIN`.

---

## 8. Formas Normales

### Primera Forma Normal (1FN)

> Una tabla está en 1FN si **todos sus atributos son atómicos** (indivisibles) y **no hay grupos repetitivos**.

**Reglas:**

- Cada celda contiene un solo valor.
- No hay columnas multivaluadas (ej: `telefonos = "3001, 3002"`).
- Cada fila es única (existe PK).
- El orden de filas y columnas no importa.

**Ejemplo — NO está en 1FN:**

| id | nombre | telefonos        |
|----|--------|------------------|
| 1  | Ana    | 3001, 3002       |
| 2  | Luis   | 3010             |

**Ejemplo — SÍ está en 1FN:**

| id | nombre | telefono |
|----|--------|----------|
| 1  | Ana    | 3001     |
| 1  | Ana    | 3002     |
| 2  | Luis   | 3010     |

---

### Segunda Forma Normal (2FN)

> Una tabla está en 2FN si está en **1FN** y **todos los atributos no llave dependen de la llave primaria completa** (no de una parte de ella).

- Solo aplica cuando la **PK es compuesta**.
- Elimina **dependencias parciales**.

**Ejemplo — NO está en 2FN** (PK = `id_pedido + id_producto`):

| id_pedido | id_producto | nombre_producto | cantidad |
|-----------|-------------|-----------------|----------|
| 1         | 100         | Lápiz           | 5        |
| 1         | 101         | Cuaderno        | 2        |

> `nombre_producto` depende solo de `id_producto`, no de la PK completa → dependencia parcial.

**Solución (2FN):**

**Pedido_Detalle**

| id_pedido | id_producto | cantidad |
|-----------|-------------|----------|
| 1         | 100         | 5        |
| 1         | 101         | 2        |

**Producto**

| id_producto | nombre_producto |
|-------------|-----------------|
| 100         | Lápiz           |
| 101         | Cuaderno        |

---

### Tercera Forma Normal (3FN)

> Una tabla está en 3FN si está en **2FN** y **ningún atributo no llave depende de otro atributo no llave** (no hay dependencias transitivas).

- Elimina **dependencias transitivas** (`A → B → C`).

**Ejemplo — NO está en 3FN:**

| id_emp | nombre | id_depto | nombre_depto |
|--------|--------|----------|--------------|
| 1      | Ana    | 10       | Ventas       |
| 2      | Luis   | 20       | Sistemas     |

> `nombre_depto` depende de `id_depto`, no directamente de `id_emp` → dependencia transitiva.

**Solución (3FN):**

**Empleado**

| id_emp | nombre | id_depto |
|--------|--------|----------|
| 1      | Ana    | 10       |
| 2      | Luis   | 20       |

**Departamento**

| id_depto | nombre_depto |
|----------|--------------|
| 10       | Ventas       |
| 20       | Sistemas     |

---

## 9. Variaciones / Formas Normales Avanzadas

### Forma Normal de Boyce-Codd (BCNF / FNBC)

> Versión más estricta de la 3FN. Una tabla está en BCNF si para **toda dependencia funcional** `X → Y`, `X` es **superllave**.

- Resuelve casos donde 3FN no es suficiente (PKs candidatas solapadas).
- Toda tabla en BCNF está en 3FN, pero no al revés.

### Cuarta Forma Normal (4FN)

> Una tabla está en 4FN si está en **BCNF** y **no contiene dependencias multivaluadas** independientes.

- Elimina hechos multivaluados independientes en una misma tabla.

**Ejemplo:** un profesor enseña **varias materias** y habla **varios idiomas** (independientes) → separar en dos tablas.

### Quinta Forma Normal (5FN / PJNF)

> Una tabla está en 5FN si está en **4FN** y no puede descomponerse en tablas más pequeñas sin pérdida de información (no hay **dependencias de unión**).

- Trata casos muy específicos de relaciones ternarias.

### Resumen de Formas Normales

| FN | Resuelve | Requisito |
|----|----------|-----------|
| 1FN | Atributos no atómicos / multivaluados | Atomicidad |
| 2FN | Dependencias parciales | Estar en 1FN |
| 3FN | Dependencias transitivas | Estar en 2FN |
| BCNF | DF donde el determinante no es superllave | Estar en 3FN |
| 4FN | Dependencias multivaluadas | Estar en BCNF |
| 5FN | Dependencias de unión | Estar en 4FN |

> En la práctica, llegar hasta **3FN o BCNF** suele ser suficiente.

---

## 10. Dependencia Funcional

> Una **dependencia funcional (DF)** `X → Y` significa que el valor de `X` determina unívocamente el valor de `Y`.

**Tipos:**

- **Total:** `Y` depende de **toda** la PK.
- **Parcial:** `Y` depende solo de **parte** de la PK (PK compuesta).
- **Transitiva:** `A → B` y `B → C`, entonces `A → C` (a través de `B`).
- **Multivaluada:** un valor de `X` se asocia con un conjunto de valores de `Y`, independiente de otros atributos.

---

## 11. Álgebra Relacional (Operadores Básicos)

| Operador | Símbolo | Descripción |
|----------|---------|-------------|
| **Selección** | σ (sigma) | Filtra filas según condición. `σ_{edad>18}(Cliente)` |
| **Proyección** | π (pi) | Selecciona columnas. `π_{nombre, email}(Cliente)` |
| **Unión** | ∪ | Combina tuplas de dos relaciones compatibles. |
| **Intersección** | ∩ | Tuplas comunes a dos relaciones. |
| **Diferencia** | − | Tuplas en R1 pero no en R2. |
| **Producto cartesiano** | × | Combina cada tupla de R1 con cada tupla de R2. |
| **Join (reunión)** | ⋈ | Combina tuplas según condición (más usado en SQL). |
| **División** | ÷ | Tuplas de R1 que están relacionadas con todas las de R2. |
| **Renombrar** | ρ (rho) | Cambia el nombre de relaciones o atributos. |

---

## 12. SQL — Comandos Esenciales

### DDL (Data Definition Language)

```sql
CREATE TABLE Estudiante (
    id_est   INT PRIMARY KEY,
    nombre   VARCHAR(50) NOT NULL,
    edad     INT CHECK (edad >= 0)
);

ALTER TABLE Estudiante ADD COLUMN email VARCHAR(80);

DROP TABLE Estudiante;

TRUNCATE TABLE Estudiante;
```

### DML (Data Manipulation Language)

```sql
INSERT INTO Estudiante (id_est, nombre, edad) VALUES (1, 'Ana', 20);

SELECT nombre, edad FROM Estudiante WHERE edad > 18 ORDER BY nombre;

UPDATE Estudiante SET edad = 21 WHERE id_est = 1;

DELETE FROM Estudiante WHERE id_est = 1;
```

### DCL (Data Control Language)

```sql
GRANT SELECT, INSERT ON Estudiante TO usuario1;
REVOKE INSERT ON Estudiante FROM usuario1;
```

### TCL (Transaction Control Language)

```sql
BEGIN;
    UPDATE Cuenta SET saldo = saldo - 100 WHERE id = 1;
    UPDATE Cuenta SET saldo = saldo + 100 WHERE id = 2;
COMMIT;   -- o ROLLBACK; en caso de error
```

### Tipos de JOIN

| Tipo | Descripción |
|------|-------------|
| `INNER JOIN` | Solo filas con coincidencia en ambas tablas. |
| `LEFT JOIN` | Todas las filas de la izquierda + coincidencias de la derecha. |
| `RIGHT JOIN` | Todas las filas de la derecha + coincidencias de la izquierda. |
| `FULL OUTER JOIN` | Todas las filas de ambas tablas. |
| `CROSS JOIN` | Producto cartesiano. |
| `SELF JOIN` | Una tabla unida consigo misma. |

```sql
SELECT c.nombre, p.fecha
FROM Cliente c
INNER JOIN Pedido p ON c.id_cliente = p.id_cliente;
```

---

## 13. Propiedades ACID

| Letra | Significado | Descripción |
|-------|-------------|-------------|
| **A** | Atomicidad | Una transacción se ejecuta **completa o no se ejecuta**. |
| **C** | Consistencia | La BD pasa de un estado válido a otro válido. |
| **I** | Aislamiento | Las transacciones concurrentes no interfieren entre sí. |
| **D** | Durabilidad | Una vez confirmada (`COMMIT`), la transacción persiste aunque falle el sistema. |

---

## 14. Conceptos Clave para la Prueba de Grado

- **Modelo conceptual** → MER (Entidad-Relación).
- **Modelo lógico** → tablas, llaves, atributos.
- **Modelo físico** → implementación real en el SGBD.
- **Diccionario de datos** → documenta cada tabla y atributo.
- **Índice (`INDEX`)** → mejora rendimiento de consultas, pero ralentiza inserciones.
- **Vista (`VIEW`)** → consulta almacenada, útil para seguridad y simplificación.
- **Procedimiento almacenado (`STORED PROCEDURE`)** → bloque de SQL reutilizable.
- **Trigger (disparador)** → se ejecuta automáticamente ante un evento (`INSERT`, `UPDATE`, `DELETE`).
- **Transacción** → conjunto de operaciones que cumplen ACID.
- **Backup / Restore** → copia y recuperación de datos.

---

## 15. Tips y Errores Comunes en el Examen

- Confundir **llave candidata** con **llave primaria**: la PK es **una** llave candidata elegida.
- Pensar que la **2FN** se aplica con PK simple: solo aplica con PK **compuesta**.
- Olvidar que la **3FN** elimina **dependencias transitivas**, no parciales.
- Una FK puede ser `NULL` (a menos que se declare `NOT NULL`).
- `DELETE` borra filas; `TRUNCATE` vacía la tabla; `DROP` elimina la tabla.
- `WHERE` filtra filas **antes** de agrupar; `HAVING` filtra **después** de `GROUP BY`.
- `UNION` elimina duplicados; `UNION ALL` los conserva.
- En relaciones **N:M** siempre se crea una **tabla intermedia**.
- Normalizar **demasiado** puede degradar el rendimiento → a veces se **desnormaliza** intencionalmente.

---

## 16. Mini-glosario

| Término | Significado |
|---------|-------------|
| **SGBD / DBMS** | Sistema Gestor de Base de Datos |
| **DDL** | Data Definition Language (`CREATE`, `ALTER`, `DROP`) |
| **DML** | Data Manipulation Language (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) |
| **DCL** | Data Control Language (`GRANT`, `REVOKE`) |
| **TCL** | Transaction Control Language (`COMMIT`, `ROLLBACK`) |
| **PK** | Primary Key (Llave Primaria) |
| **FK** | Foreign Key (Llave Foránea) |
| **DF** | Dependencia Funcional |
| **FN** | Forma Normal |
| **BCNF** | Boyce-Codd Normal Form |
| **MER** | Modelo Entidad-Relación |
| **ACID** | Atomicity, Consistency, Isolation, Durability |

---

> **Tip final:** practica diseñando un MER, conviértelo a tablas, identifica PK y FK, y aplica 1FN → 2FN → 3FN paso a paso. Eso cubre el 80 % de cualquier prueba de grado en bases de datos.
