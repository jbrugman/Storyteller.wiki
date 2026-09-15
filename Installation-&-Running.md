# Installation & Running

Storyteller provides two separate applications:

- API and web interface — recommended for everyday use.
- CLI — retained for benchmarking, diagnostics, and terminal use.

Both applications use the same story engine and H2 persistence.

The web interface is now the recommended way to use Storyteller. It provides a considerably smoother and more complete
experience than the CLI, especially for navigating long stories, managing sessions, editing settings, attaching images,
and reviewing memory. The CLI remains available for now because it is still useful for benchmarking, diagnostics, and
lightweight terminal-based workflows.

## Prerequisites
* **Java**: JDK 25 or higher
* **Build Tool**: Apache Maven (`mvn`) when building from source.
* **A running OpenAI-compatible model server, or a configured hosted backend such as Google Gemini Cloud.

---

## 1. Standard JAR Build & Execution

### Build from source
```bash
git clone https://github.com/jbrugman/Assistant.git
cd Assistant
mvn -q package
```

This compiles the code and generates the runnables JARS at 
- CLI: `storyteller-api/target/storyteller-api-x.x.x-all.jar` 
- API: `storyteller-cli/target/storyteller-cli-x.x.x-all.jar`

## Run the Application
`java -jar storyteller-cli/target/storyteller-cli-x.x.x-all.jar`

Then open a browser and go to `http://localhost:7070` or `https://localhost:7443`


# Native GraalVM Build
Storyteller supports native compilation for both the CLI as the API:
```bash
mvn -Pnative -DskipTests package`
mvn -pl storyteller-api -am -Pnative-api -DskipTests package
```

Run the compiled native executable:
```bash
./storyteller-api/target/storyteller-api`
```