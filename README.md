# Micronaut: Building a Java REST Application

Technical presentation for **Team Project – IT**, topic **A13**, **Basic track (assignment grade 3.0)**.

This English presentation explains Micronaut through an illustrative book catalogue API. The planned speaking time is **46 minutes across 34 slides**, with the same complete 5,611-word English narration in the PowerPoint speaker notes and a separate TXT file. The 46-minute plan assumes approximately 122 spoken words per minute. The submitted video must actually run for at least 40 minutes. Planned timings do not establish the duration of a recording.

## Authors and contributions

| Team member | Student ID | Course GitHub username | Proposed speaking allocation |
| --- | --- | --- | --- |
| Denys Pavlenko | 79787 | `79787` | Slides 1–17, planned 23:10 |
| Arsenii Kravets | 79792 | `79792` | Slides 18–34, planned 22:50 |

**TODO before submission:** describe each person's actual preparation, research, technical checking, slide editing and recording work. Link to the corresponding commits or pull requests. The speaking allocation above is a proposed plan, not evidence that either person has completed particular work. Keep the contribution history when copying the shared repository.

## Submission links

Replace all three TODO entries with real, accessible URLs in **each student's own repository**.

- **This student's GitHub repository:** **TODO: paste this repository's full URL**
- **Shared YouTube recording:** **TODO: paste the uploaded recording URL**
- **Direct editable PowerPoint URL:** **TODO: paste the full URL to presentation.pptx in this repository**

An unlisted YouTube video is acceptable. The lecturer must be able to access the repository, video and editable PowerPoint.

## Presentation materials

- [Editable presentation with complete speaker notes](presentation.pptx)
- [Complete English voiceover script](doc/voiceover-script.txt)
- [Illustrative Java snippets and API examples](doc/reference-snippets.md)
- [Submission checklist](doc/submission-checklist.md)
- [Decorative image credits and generation prompt](doc/visual-credits.txt)

The Basic track does not require a working application. This package contains theoretical explanations, diagrams, illustrative Java snippets and conceptual request/response examples. It does not claim that a runnable application was built, that requests were executed or that tests passed.

## Learning objectives

After the presentation, a viewer should be able to:

1. Explain Micronaut's compile-time bean metadata and distinguish compilation from runtime object creation.
2. Trace an HTTP request through routing, JSON binding, validation, controller and service logic.
3. Describe constructor injection, singleton scope and the responsibilities of each application layer.
4. Read a small Java REST API using records, `@Serdeable`, `@Controller`, `@Body` and Jakarta validation.
5. Choose meaningful HTTP status codes for creation, collection reads, missing resources and deletion.
6. Explain configuration, blocking database work, Micronaut Data and the purpose of API tests.
7. Discuss the limits of an in-memory example and the additional work needed for persistence and deployment.

## Contents and planned timestamps

**These timestamps are a rehearsal plan. Replace them with actual video timestamps after recording and check that the speaker notes match the narration.** Denys presents from 00:00 to 23:10, followed by Arsenii from 23:10 to 46:00.

| Planned start | Slide | Topic | Proposed speaker |
| --- | --- | --- | --- |
| 00:00 | 01 | Micronaut: Building a Java REST Application | Denys |
| 00:55 | 02 | The presentation roadmap | Denys |
| 02:05 | 03 | A small book catalogue | Denys |
| 03:20 | 04 | The REST API contract | Denys |
| 04:40 | 05 | An HTTP exchange | Denys |
| 06:00 | 06 | Micronaut in a Java application | Denys |
| 07:15 | 07 | Compilation and runtime | Denys |
| 08:40 | 08 | Constructor injection | Denys |
| 10:00 | 09 | The example toolchain | Denys |
| 11:40 | 10 | Project structure | Denys |
| 12:50 | 11 | The request lifecycle | Denys |
| 14:10 | 12 | A first controller | Denys |
| 15:25 | 13 | DTOs and JSON serialization | Denys |
| 17:05 | 14 | Request validation | Denys |
| 18:50 | 15 | The service layer | Denys |
| 20:05 | 16 | Creating a book | Denys |
| 21:50 | 17 | Reading and deleting books | Denys |
| 23:10 | 18 | Injecting the catalogue service | Arsenii |
| 24:20 | 19 | POST /books | Arsenii |
| 26:05 | 20 | GET collection and item | Arsenii |
| 27:25 | 21 | DELETE /books/{id} | Arsenii |
| 28:40 | 22 | A successful request walkthrough | Arsenii |
| 30:30 | 23 | Two error paths | Arsenii |
| 31:50 | 24 | The status code contract | Arsenii |
| 33:10 | 25 | External configuration | Arsenii |
| 34:40 | 26 | Blocking work and the event loop | Arsenii |
| 36:00 | 27 | Testing at three levels | Arsenii |
| 37:20 | 28 | An HTTP integration test | Arsenii |
| 39:05 | 29 | A persistence extension | Arsenii |
| 40:25 | 30 | Packaging and operations | Arsenii |
| 41:35 | 31 | Framework trade-offs | Arsenii |
| 42:50 | 32 | Check the request flow | Arsenii |
| 44:10 | 33 | What the catalogue example explains | Arsenii |
| 45:15 | 34 | Sources and further reading | Arsenii |

Planned finish: **46:00**.

## Example API and technical scope

The educational baseline is **Micronaut Framework 4.x with JDK 21**. This is a deliberate version choice, not a claim about the newest Micronaut release. Micronaut 5 has a different Java baseline. Select compatible 4.x dependencies and annotation processors if developing a runnable extension.

| Method and path | Example purpose | Expected outcome |
| --- | --- | --- |
| `POST /books` | Create a book with nonblank title and author | `201 Created`, response body and `Location` |
| `GET /books` | List the catalogue | `200 OK`, possibly an empty JSON array |
| `GET /books/{id}` | Read a particular book | `200 OK` or `404 Not Found` |
| `DELETE /books/{id}` | Remove an existing book | `204 No Content` or `404 Not Found` |

The in-memory example covers creation, reading and deletion. It does not implement update and is not a full CRUD application. Storage is process-local and disappears on restart. Concurrent map operations and atomic IDs illustrate safe individual operations, not database transactions or durable persistence.

Database access, Micronaut Data, build/run commands and test code are discussed as concepts or possible extensions. **No build, runtime or test execution is claimed for this theoretical submission.** If the team later demonstrates a runnable project, include its complete source, pinned prerequisites, precise build/run/test instructions, sample configuration without secrets and actual execution evidence.

## Recording and individual submission

1. Verify the supplied GitHub usernames and record actual contributions. Confirm both student IDs on the title slide.
2. Rehearse the full presentation and record at least 40 minutes. Keep the speaker notes consistent with the final narration.
3. Upload the shared video to YouTube and verify lecturer access.
4. Each student publishes a complete copy of the shared repository under their own course GitHub account, retaining the shared contribution history.
5. Complete all three submission links above and replace planned timestamps with actual video timestamps.
6. Each student individually submits their own repository URL, the shared YouTube URL and the direct editable PPTX URL in the designated Platon assignment.

**Presentation deadline: Wednesday, 9 December 2026, 23:59 Warsaw time (Europe/Warsaw).** The presentation assignment grade is separate from the final course grade.

## References

Technical sources were checked on 9 December 2026. Versioned 4.x documentation supports the educational baseline. Unversioned or `latest` module guides explain concepts and must not be used to select dependencies for a 4.x build without checking compatibility.

- [Micronaut Framework 4.x guide: DI, routing, validation and HTTP clients](https://micronaut-projects.github.io/micronaut-docs-mn4/4.7.6/guide/index.html)
- [Micronaut Framework 4.x HTTP response API](https://docs.micronaut.io/4.9.9/api/io/micronaut/http/HttpResponse.html)
- [Micronaut Validation guide](https://micronaut-projects.github.io/micronaut-validation/4.12.0/guide/)
- [Micronaut Serialization guide](https://micronaut-projects.github.io/micronaut-serialization/latest/guide/)
- [Micronaut Test guide](https://micronaut-projects.github.io/micronaut-test/latest/guide/)
- [Micronaut Data 4.x guide](https://micronaut-projects.github.io/micronaut-data/4.14.2/guide/)
- [HTTP semantics, RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html)
- [Official record and Jakarta validation example](https://micronaut-projects.github.io/micronaut-guides/latest/micronaut-openapi-swagger-ui-gradle-java.html)
- [Micronaut platform releases](https://github.com/micronaut-projects/micronaut-platform/releases)
- [Micronaut 5 Java 25 baseline and comparison with 4.x](https://micronaut.io/2026/04/27/micronaut-framework-5-0-with-java-25-baseline/)
- [Course assessment requirements](https://vistula.devlabs.pl/grading/?doc=student-assessment-requirements)
- [Course presentation repository guide](https://vistula.devlabs.pl/grading/?doc=presentation-repository-guide)
- [Official assessment document on GitHub](https://github.com/jakubsitekai/vistula-claude-glm/blob/main/grading/student-assessment-requirements.md)
- [Official repository guide on GitHub](https://github.com/jakubsitekai/vistula-claude-glm/blob/main/grading/presentation-repository-guide.md)
- [Official topic catalogue, A13](https://github.com/jakubsitekai/vistula-claude-glm/blob/main/grading/presentation-topics.md)

The Java examples and diagrams were prepared for this presentation. Check the licences and provide attribution before adding third-party code or media. AI assistance was used to prepare the materials; the authors remain responsible for technical correctness and their ability to explain the content.
