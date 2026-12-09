# Illustrative Java snippets and API examples

These original snippets support the Basic-track theoretical presentation. They are **not a complete runnable project**, and no compilation, HTTP execution or test result is claimed. The educational baseline is **Micronaut Framework 4.x and JDK 21**. Each public type belongs in its own appropriately named `.java` file within a consistent package.

A runnable extension would need a generated application entry point, a compatible Micronaut 4.x platform and build, serialization and validation dependencies and annotation processors, HTTP client/test dependencies, and configuration. Pin compatible versions rather than mixing module versions from current `latest` guides.

The example covers create, read and delete. An update endpoint is outside its scope.

## CreateBookRequest.java

```java
import io.micronaut.serde.annotation.Serdeable;
import jakarta.validation.constraints.NotBlank;

@Serdeable
public record CreateBookRequest(
    @NotBlank String title,
    @NotBlank String author) {}
```

## Book.java

```java
import io.micronaut.serde.annotation.Serdeable;

@Serdeable
public record Book(long id, String title, String author) {}
```

## BookService.java

```java
import jakarta.inject.Singleton;
import java.util.List;
import java.util.Optional;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicLong;

@Singleton
public class BookService {
    private final ConcurrentHashMap<Long, Book> books =
        new ConcurrentHashMap<>();
    private final AtomicLong ids = new AtomicLong();

    public Book create(CreateBookRequest request) {
        long id = ids.incrementAndGet();
        Book book = new Book(id, request.title(), request.author());
        books.put(id, book);
        return book;
    }

    public Optional<Book> find(long id) {
        return Optional.ofNullable(books.get(id));
    }

    public List<Book> list() {
        return books.values().stream()
            .sorted(java.util.Comparator.comparingLong(Book::id))
            .toList();
    }

    public boolean delete(long id) {
        return books.remove(id) != null;
    }
}
```

## BookController.java

```java
import io.micronaut.http.HttpResponse;
import io.micronaut.http.annotation.*;
import io.micronaut.validation.Validated;
import jakarta.validation.Valid;
import java.net.URI;
import java.util.List;

@Validated
@Controller("/books")
public class BookController {
    private final BookService service;

    public BookController(BookService service) {
        this.service = service;
    }

    @Get
    public List<Book> list() {
        return service.list();
    }

    @Get("/{id}")
    public HttpResponse<Book> get(long id) {
        return service.find(id)
            .map(HttpResponse::ok)
            .orElseGet(HttpResponse::notFound);
    }

    @Post
    public HttpResponse<Book> create(@Body @Valid CreateBookRequest request) {
        Book book = service.create(request);
        URI location = URI.create("/books/" + book.id());
        return HttpResponse.created(book, location);
    }

    @Delete("/{id}")
    public HttpResponse<Void> delete(long id) {
        return service.delete(id)
            ? HttpResponse.noContent()
            : HttpResponse.notFound();
    }
}
```

## BookControllerTest.java

```java
import io.micronaut.http.*;
import io.micronaut.http.client.HttpClient;
import io.micronaut.http.client.annotation.Client;
import io.micronaut.http.client.exceptions.HttpClientResponseException;
import io.micronaut.test.extensions.junit5.annotation.MicronautTest;
import jakarta.inject.Inject;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

@MicronautTest
class BookControllerTest {
    @Inject @Client("/") HttpClient client;

    @Test
    void createsBook() {
        var request = new CreateBookRequest("Dune", "Frank Herbert");
        HttpResponse<Book> response = client.toBlocking()
            .exchange(HttpRequest.POST("/books", request), Book.class);
        assertEquals(HttpStatus.CREATED, response.getStatus());
        assertEquals("Dune", response.body().title());
    }

    @Test
    void rejectsBlankTitle() {
        var request = new CreateBookRequest("", "Frank Herbert");
        var error = assertThrows(HttpClientResponseException.class,
            () -> client.toBlocking().exchange(
                HttpRequest.POST("/books", request), Book.class));
        assertEquals(HttpStatus.BAD_REQUEST, error.getStatus());
    }
}
```

## Conceptual request and response examples

Create a book:

```http
POST /books HTTP/1.1
Content-Type: application/json

{"title":"Dune","author":"Frank Herbert"}
```

Expected contract, with an example server-assigned ID:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /books/1

{"id":1,"title":"Dune","author":"Frank Herbert"}
```

Use the returned ID and `Location` rather than assuming that every request creates ID 1.

| Scenario | Expected status | Response body |
| --- | --- | --- |
| Read the created book | 200 | Book JSON |
| Read an empty collection | 200 | `[]` |
| Read a missing numeric ID | 404 | Error handling depends on configuration |
| Create with a blank title | 400 | Validation error details depend on version/configuration |
| Delete an existing book | 204 | No body |
| Delete the same book again | 404 | No matching resource |
| Read a nonnumeric path ID | 400 | Parameter binding error |

DELETE remains idempotent when repeated responses differ: repeating deletion leaves the intended resource state unchanged. GET is safe and idempotent. Ordinary POST creation is generally not idempotent.

## Important interpretation details

- Annotation processors generate metadata during compilation. The application still creates instances and handles configuration at runtime.
- `@Singleton` shares one service instance within the application context. The concurrent map and atomic counter support concurrent individual operations; they do not provide durable storage or database transactions.
- `@Validated`, `@Valid` and Jakarta constraints require compatible validation dependencies and annotation processing.
- `@Serdeable` supports Micronaut Serialization. Install the matching processor and runtime dependencies.
- The in-memory map loses its contents on restart and is local to one process.
- Database access through blocking JDBC requires an appropriate executor, such as `@ExecuteOn(TaskExecutors.BLOCKING)`. A quick in-memory map lookup does not need this annotation.
- The test methods illustrate how a Micronaut HTTP client can verify behavior. **They have not been executed for this presentation.** Further tests should retrieve generated IDs instead of relying on test order.

## Official references

- [Micronaut 4.x core guide](https://micronaut-projects.github.io/micronaut-docs-mn4/4.7.6/guide/index.html)
- [HttpResponse API](https://docs.micronaut.io/4.9.9/api/io/micronaut/http/HttpResponse.html)
- [Validation module](https://micronaut-projects.github.io/micronaut-validation/4.12.0/guide/)
- [Serialization](https://micronaut-projects.github.io/micronaut-serialization/latest/guide/)
- [Micronaut Test](https://micronaut-projects.github.io/micronaut-test/latest/guide/)

The unversioned module guides explain concepts. Check Micronaut 4.x compatibility before choosing actual dependency versions.
