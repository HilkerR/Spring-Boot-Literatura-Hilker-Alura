📚 Challenge Literalura
✨ Bienvenido(a) a Literalura
Literalura es una aplicación de consola desarrollada como parte del programa Alura Latam, creada por Hilker Cifuentes.
Permite gestionar tu biblioteca personal y consultar información de libros y autores en tiempo real gracias a la API de Gutendex.

🚀 Funcionalidades
Con Literalura puedes:

🔍 Buscar libros por título o autor.

📋 Listar todos los libros y autores registrados en tu base de datos.

🧑‍🎓 Filtrar autores vivos en un año específico.

🌍 Listar libros por idioma.

📈 Obtener el Top 10 de libros más buscados.

📊 Generar estadísticas de descargas.

⚙️ ¿Cómo funciona?
Consulta online: Se conecta a la API de Gutendex para obtener información actualizada sobre libros y autores.

Persistencia local: Guarda los resultados en una base de datos PostgreSQL para acceder a ellos incluso sin conexión.

Interfaz de consola: Un menú interactivo guía al usuario para realizar búsquedas, listados y generar estadísticas.

🗂 Estructura del proyecto
bash
Copy
Edit
src/main/java
 └── com.alura.literalura
     ├── model        # Clases de dominio (Libro, Autor)
     ├── repository   # Interfaces de acceso a la base de datos (Spring Data JPA)
     ├── service      # Lógica de negocio
     └── principal    # Clase principal y flujo de interacción con el usuario
src/main/resources    # Archivos de configuración (application.properties)
pom.xml               # Dependencias y configuración de Maven
🛠 Tecnologías utilizadas
☕ Java 21

🌱 Spring Boot 3.5.4

🗄 Spring Data JPA

🐘 PostgreSQL

🌐 Gutendex API

▶️ Ejecución
Clona el repositorio:

bash
Copy
Edit
git clone https://github.com/tu-usuario/literalura.git
Configura la conexión a la base de datos en application.properties.

Ejecuta el proyecto con Maven:

bash
Copy
Edit
mvn spring-boot:run
Interactúa con el menú desde la consola.

🖥 Ejemplo de uso en consola
markdown
Copy
Edit
----- 📚 Bienvenido(a) a Literalura 📚 -----
--------------------------------------------
             📑 MENU PRINCIPAL 📑
--------------------------------------------
1 - Buscar Libros por Título
2 - Buscar Autor por Nombre
3 - Listar Libros Registrados
4 - Listar Autores Registrados
5 - Listar Autores Vivos
6 - Listar Libros por Idioma
7 - Listar Autores por Año
8 - Top 10 Libros más Buscados
9 - Generar Estadísticas
--------------------------------------------
0 - 🆗 SALIR DEL PROGRAMA 🆗
--------------------------------------------
Elija una opción: 
📌 Notas
La primera búsqueda se realiza en la API y guarda el resultado en tu base de datos.

Si buscas un libro previamente registrado, se recupera directamente de la base de datos.

