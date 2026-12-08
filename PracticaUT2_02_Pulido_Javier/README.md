# Práctica 02: Diseña una base de datos de grafos con Neo4j


## 1. Definir el Problema y los Accesos

### 1.1 Escenario Elegido y Usuarios (Caso BookLoop)
* **Escenario:** Plataforma literaria **BookLoop**, una comunidad donde los usuarios registran los libros que leen, los puntúan, participan en clubes de lectura y se prestan libros físicos entre sí, creando cadenas de intercambio.
* **Usuarios y sistemas que interactúan:**
  * **Lector:** Registra sus lecturas (leído, quiero leer), valora los libros, sigue a otros lectores afines, se une a clubes de lectura y registra a quién ha prestado sus libros físicos.
  * **Autor:** Creador de las obras; su perfil agrupa su bibliografía completa y permite ver su popularidad en la comunidad.
  * **Analista de Comunidad:** Examina las cadenas de préstamos de libros para ver cómo viaja un ejemplar físico, y analiza las tendencias de géneros más leídos.
  * **Motor de Recomendaciones (Librero Virtual):** Analiza en tiempo real los patrones de lectura y los grafos sociales (qué leen los amigos del usuario) para sugerir la próxima lectura.

### 1.2 Seis Preguntas de Negocio que la Base de Datos Debe Responder
1. *¿Cuáles son todos los libros escritos por un autor concreto (ej. 'Brandon Sanderson'), indicando su año de publicación y categoría literaria?*
2. *¿A quién le ha prestado libros un usuario, y existe alguna cadena de préstamos de más de dos saltos (ej. Ana prestó a Luis, y Luis prestó a Carlos)?*
3. *¿Qué libros con una puntuación mayor a 4 estrellas han leído mis amigos (a los que sigo) que yo todavía no he leído (recomendación social)?*
4. *¿Qué usuarios comparten una alta afinidad literaria conmigo (han leído y valorado positivamente al menos 3 libros idénticos a los míos)?*
5. *¿Cuál es el camino más corto de conexiones (`shortestPath`) entre dos lectores que no se conocen, a través de libros leídos en común o clubes de lectura compartidos?*
6. *Al terminar de leer un libro, ¿cómo registro transaccionalmente esa acción, añadiendo mi puntuación y actualizando la fecha con `MERGE` y `SET`?*

### 1.3 Datos con Mayor Frecuencia de Lectura y Escritura
* **Lecturas masivas en caliente (aprox. 85% del tráfico):** Cargar el muro inicial con las últimas lecturas de los amigos, consultar la ficha técnica de un libro y obtener recomendaciones instantáneas.
* **Escrituras y actualizaciones (aprox. 15% del tráfico):** Cambiar el estado de un libro (de "leyendo" a "leído"), asignar puntuación en estrellas, registrar un nuevo préstamo físico o comenzar a seguir a un nuevo lector.

### 1.4 Requisitos de Seguridad, Privacidad, Disponibilidad y Crecimiento
* **Seguridad y Privacidad:** Las cadenas de préstamos son privadas por defecto. La baja de un usuario ejecuta `DETACH DELETE` borrando sus reseñas y seguimientos, pero manteniendo intactos los nodos de Autores y Libros.
* **Disponibilidad:** Arquitectura en clúster (Causal Clustering de Neo4j) para asegurar que la app no sufra interrupciones.
* **Crecimiento escalable:** Para evitar **supernodos**, categorías inmensas como `Ficción` no se recorren en el primer salto de una consulta de recomendación; la consulta parte de las conexiones directas de los Lectores.

---

## 2. Diseñar el Grafo de Nodos y Relaciones

```mermaid
flowchart LR
    L1["Lector: Ana"] -->|SIGUE_A| L2["Lector: Luis"]
    L1 -->|LEE: 5 estrellas| B1["Libro: El Imperio Final"]
    L2 -->|LEE: 4 estrellas| B1
    L2 -->|LEE: 5 estrellas| B2["Libro: Fundación"]
    
    L1 -->|PRESTO_A| L3["Lector: Carlos"]
    
    A1["Autor: Brandon Sanderson"] -->|ESCRIBE| B1
    A2["Autor: Isaac Asimov"] -->|ESCRIBE| B2
    
    B1 -->|PERTENECE_A| C1["Categoria: Fantasía"]
    B2 -->|PERTENECE_A| C2["Categoria: Ciencia Ficción"]
    
    style L1 fill:#e0f2fe,stroke:#0284c7,stroke-width:2px
    style L2 fill:#e0f2fe,stroke:#0284c7,stroke-width:2px
    style L3 fill:#e0f2fe,stroke:#0284c7,stroke-width:2px
    style B1 fill:#fef3c7,stroke:#d97706,stroke-width:2px
    style B2 fill:#fef3c7,stroke:#d97706,stroke-width:2px
    style A1 fill:#fce7f3,stroke:#db2777,stroke-width:2px
    style A2 fill:#fce7f3,stroke:#db2777,stroke-width:2px
    style C1 fill:#dcfce7,stroke:#16a34a,stroke-width:2px
    style C2 fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

### 2.1 Etiquetas de Nodos y Tipos de Relaciones
1. **Etiquetas de Nodos (`Labels`):**
   * `:Lector` (`id`, `nombre`, `alias`, `pais`)
   * `:Libro` (`id`, `titulo`, `paginas`, `publicacion`)
   * `:Autor` (`id`, `nombre`, `nacionalidad`)
   * `:Categoria` (`id`, `nombre`)
2. **Tipos de Relaciones (`Relationships`):**
   * `(:Lector)-[:SIGUE_A {desde: "2023-01-10"}]->(:Lector)`
   * `(:Lector)-[:LEE {estado: "leído", puntuacion: 5}]->(:Libro)`
   * `(:Lector)-[:PRESTO_A {libro_id: "LIB-01", fecha: "2026-10-15"}]->(:Lector)`
   * `(:Autor)-[:ESCRIBE]->(:Libro)`
   * `(:Libro)-[:PERTENECE_A]->(:Categoria)`

### 2.2 Nodos y Relaciones de Ejemplo en Cypher
```cypher
CREATE (a1:Autor {
  id: "AUT-01",
  nombre: "Brandon Sanderson",
  nacionalidad: "EEUU"
})
CREATE (b1:Libro {
  id: "LIB-01",
  titulo: "El Imperio Final",
  paginas: 688,
  publicacion: 2006
})
CREATE (c1:Categoria {id: "CAT-01", nombre: "Fantasía Épica"})
CREATE (a1)-[:ESCRIBE]->(b1)
CREATE (b1)-[:PERTENECE_A]->(c1);

CREATE (a2:Autor {
  id: "AUT-02",
  nombre: "Isaac Asimov",
  nacionalidad: "Rusia/EEUU"
})
CREATE (b2:Libro {
  id: "LIB-02",
  titulo: "Fundación",
  paginas: 255,
  publicacion: 1951
})
CREATE (a2)-[:ESCRIBE]->(b2);

CREATE (l1:Lector {id: "LEC-01", nombre: "Ana", pais: "ES"})
CREATE (l2:Lector {id: "LEC-02", nombre: "Luis", pais: "ES"})
CREATE (l1)-[:SIGUE_A {desde: "2024-02-01"}]->(l2)
CREATE (l1)-[:LEE {estado: "leído", puntuacion: 5}]->(b1)
CREATE (l2)-[:LEE {estado: "leído", puntuacion: 4}]->(b2);
```

### 2.3 Justificación Técnica frente a SQL y Documentos
* **Frente a SQL:** En relacional, trazar cadenas de préstamos requiere múltiples `JOIN` y consultas recursivas costosas. En Neo4j, los punteros de memoria directos permiten recorrer saltos en milisegundos.
* **Frente a MongoDB:** Incrustar los libros leídos dentro de los documentos de usuario destruye la flexibilidad para calcular afinidades globales o cruzar recomendaciones entre lectores.

### 2.4 Estrategia de Identificadores y Propiedades en Relaciones
IDs únicos de negocio (`id: "LIB-01"`) validados mediante constraints, guardando los metadatos dinámicos (puntuación, fecha de lectura, estado) directamente en las propiedades de las relaciones.

### 2.5 Límites del Modelo y Antipatrones Evitados
Evitar supernodos categorizando por subgéneros específicos en vez de categorías globales masivas, y no registrar cada evento individual como un nodo independiente de log.

---

## 3. Implementar Restricciones, Índices y Carga de Datos

### 3.1 Restricciones de Unicidad
```cypher
CREATE CONSTRAINT constraint_lector_id IF NOT EXISTS FOR (l:Lector) REQUIRE l.id IS UNIQUE;
CREATE CONSTRAINT constraint_libro_id IF NOT EXISTS FOR (b:Libro) REQUIRE b.id IS UNIQUE;
CREATE CONSTRAINT constraint_autor_id IF NOT EXISTS FOR (a:Autor) REQUIRE a.id IS UNIQUE;
CREATE CONSTRAINT constraint_categoria_id IF NOT EXISTS FOR (c:Categoria) REQUIRE c.id IS UNIQUE;
```

### 3.2 Índices Secundarios
```cypher
CREATE INDEX index_libro_titulo IF NOT EXISTS FOR (b:Libro) ON (b.titulo);
CREATE INDEX index_autor_nombre IF NOT EXISTS FOR (a:Autor) ON (a.nombre);
```

![Evidencia de Restricciones e Índices](./1.png)

### 3.3 Carga de Datos Idempotente con `MERGE`
```cypher
MERGE (c1:Categoria {id: "CAT-01"}) ON CREATE SET c1.nombre = "Fantasía Épica";
MERGE (a1:Autor {id: "AUT-01"}) ON CREATE SET a1.nombre = "Brandon Sanderson", a1.nacionalidad = "EEUU";
MERGE (b1:Libro {id: "LIB-01"}) ON CREATE SET b1.titulo = "El Imperio Final", b1.paginas = 688, b1.publicacion = 2006;
MERGE (l1:Lector {id: "LEC-01"}) ON CREATE SET l1.nombre = "Ana", l1.alias = "AnaReads";
MERGE (l2:Lector {id: "LEC-02"}) ON CREATE SET l2.nombre = "Luis", l2.alias = "LuisSciFi";

MERGE (a1)-[:ESCRIBE]->(b1);
MERGE (b1)-[:PERTENECE_A]->(c1);
MERGE (l1)-[:SIGUE_A {desde: "2023-01-10"}]->(l2);
MERGE (l1)-[:LEE {estado: "leído", puntuacion: 5}]->(b1);
MERGE (l1)-[:PRESTO_A {libro_id: "LIB-01", fecha: "2026-10-15"}]->(l2);
```

![Visualización del Grafo BookLoop](./2.png)

### 3.4 Evidencia del Plan de Ejecución con `PROFILE`
```cypher
PROFILE MATCH (a:Autor {nombre: "Brandon Sanderson"})-[:ESCRIBE]->(b:Libro)
RETURN a.nombre, b.titulo;
```
*(Comprobación: La traza muestra un operador `NodeIndexSeek` utilizando el índice secundario de autor sin barrido global).*

![Plan de Ejecución con PROFILE usando Index Seek](./3.png)

---

## 4. Resolver Consultas Cypher y Caminos Complejos

### 4.1 Operación Básica con `MERGE` y `SET`
```cypher
MATCH (l:Lector {id: "LEC-01"}), (b:Libro {id: "LIB-01"})
MERGE (l)-[r:LEE]->(b)
ON CREATE SET r.estado = "leído", r.puntuacion = 5, r.fecha = "2026-10-26"
ON MATCH SET r.puntuacion = 5, r.fecha = "2026-10-26"
RETURN l.nombre, b.titulo, r.puntuacion;
```

### 4.2 Consulta de 1 Salto (Bibliografía)
```cypher
MATCH (a:Autor {nombre: "Brandon Sanderson"})-[:ESCRIBE]->(b:Libro)-[:PERTENECE_A]->(c:Categoria)
RETURN a.nombre AS Autor, b.titulo AS Libro, b.publicacion AS Anio, c.nombre AS Categoria;
```

### 4.3 Consulta Multi-Salto (Recomendación Social)
```cypher
MATCH (yo:Lector {nombre: "Ana"})-[:SIGUE_A]->(amigo:Lector)-[r:LEE]->(b:Libro)
WHERE r.puntuacion >= 4 AND NOT (yo)-[:LEE]->(b)
RETURN DISTINCT b.titulo AS Recomendacion, amigo.nombre AS LeidoPor, r.puntuacion AS Nota
ORDER BY r.puntuacion DESC;
```

![Resultado de Recomendación Social](./4.png)

### 4.4 Cadena de Préstamos (Multi-salto avanzado)
```cypher
MATCH cadena = (origen:Lector {nombre: "Ana"})-[:PRESTO_A*1..5]->(destino:Lector)
RETURN origen.nombre AS Propietario, destino.nombre AS PoseedorActual, length(cadena) AS Saltos;
```

### 4.5 Camino más corto (`shortestPath`)
```cypher
MATCH (origen:Lector {nombre: "Ana"}), (destino:Lector {nombre: "Luis"})
MATCH p = shortestPath((origen)-[:SIGUE_A|LEE*..6]-(destino))
RETURN p, length(p) AS Distancia;
```

---

## 5. Comparativa Técnica, Seguridad y Copias

### 5.1 Comparativa SQL vs Neo4j
En SQL, realizar una búsqueda de recomendaciones o cadenas de préstamos recursivas requiere múltiples `JOIN` que bloquean las tablas. En Neo4j, la **Adyacencia Libre de Índices** permite recorrer punteros de memoria directos en tiempo $O(1)$ por cada salto, sin importar el volumen de datos.

### 5.2 Copias de Seguridad y Restauración
```bash
# Crear volcado de la base de datos
neo4j-admin database dump neo4j --to-path=/var/lib/neo4j/backups/bookloop.dump

# Restaurar base de datos
neo4j-admin database load neo4j --from-path=/var/lib/neo4j/backups/bookloop.dump --overwrite-destination=true
```

### 5.3 Seguridad y Control de Accesos (RBAC)
```cypher
CREATE ROLE LectorApp IF NOT EXISTS;
GRANT READ ON GRAPH neo4j ELEMENTS * TO LectorApp;

CREATE ROLE AdminGrafo IF NOT EXISTS;
GRANT ALL GRAPH PRIVILEGES ON GRAPH neo4j TO AdminGrafo;
```

### 5.4 Cuándo NO Usar Neo4j
1. Operaciones masivas de analítica cuantitativa u OLAP puro sobre tablas financieras sin relaciones de grafo.
2. Búsquedas intensivas de texto plano y resumen documental masivo (para lo cual se emplean motores como Elasticsearch).

---

