
# LiterAlura

Catálogo de livros via console, consumindo a API Gutendex e salvando em banco H2 via JPA/Hibernate.

## Requisitos
- JDK 17+
- Maven 3.9+

## Executar
```bash
mvn clean package
java -jar target/literalura-0.0.1-SNAPSHOT.jar
# ou
mvn spring-boot:run
```

## Funcionalidades
- Buscar e salvar livro por título (via API)
- Listar livros cadastrados
- Listar autores cadastrados
- Filtrar livros por idioma
- Top 10 livros por downloads

## Observação
A API utilizada é a Gutendex (Project Gutenberg): https://gutendex.com/
