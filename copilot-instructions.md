# Soc Ops Workspace Instructions

## 🚀 Pre-Commit Development Checklist

Before pushing code, **ALWAYS** run:

```bash
cd socops
./mvnw clean package  # Build with Maven
./mvnw test           # Run full test suite
```

If either fails, fix issues before committing. No exceptions.

---

## Project Overview

**Soc Ops**: Social Bingo game for mixers. Spring Boot 3.4.2 + Java 21 + Thymeleaf templates with custom CSS utilities.

**Key Links**: [Lab Guide](workshop/GUIDE.md) | [README](README.md) | [CSS Utilities](/.github/instructions/css-utilities.instructions.md)

## Quick Start

```bash
cd socops
./mvnw spring-boot:run      # Start at localhost:8080
./mvnw test                 # Run tests
./mvnw clean package        # Build JAR
```

## Project Structure

```
socops/src/
├── main/java/com/socops/
│   ├── web/BingoRestController.java    # REST endpoints
│   ├── service/BoardAssembler.java     # Game logic
│   ├── model/{BingoCell, PlayPhase...} # Domain objects
│   ├── data/IcebreakerPrompts.java     # Question data
│   └── SocOpsApplication.java          # Entry point
├── main/resources/
│   ├── templates/game.html             # Thymeleaf template
│   ├── static/css/app.css              # Utility CSS
│   └── application.properties          # Spring config
└── test/java/com/socops/service/
    └── BoardAssemblerTests.java        # JUnit 5 tests
```

## Code Organization

**Controllers** (`web/`): Handle HTTP requests → route to services → return JSON/templates  
**Services** (`service/`): Business logic (e.g., `BoardAssembler` generates game boards)  
**Models** (`model/`): Domain objects (`BingoCell`, `PlayPhase`, `WinningStreak`)  
**Data** (`data/`): Constants & data loaders (e.g., `IcebreakerPrompts`)

**Frontend**: Thymeleaf templates with vanilla JS. Styling via custom CSS utilities in `app.css` (layout, spacing, colors, typography—no external framework).

## Common Tasks

| Task | How To |
|------|--------|
| **Add a game question** | Edit `IcebreakerPrompts.java`, rebuild |
| **Update game logic** | Edit `BoardAssembler.java`, add tests, run `./mvnw test` |
| **Style changes** | Edit `app.css` or `game.html`, hot reloads instantly |
| **New REST endpoint** | Add method to `BingoRestController` with `@GetMapping`/`@PostMapping`, return JSON |
| **Unit tests** | Create class in `src/test/java`, use JUnit 5 (`@Test`, `@BeforeEach`), run `./mvnw test` |

## Setup & Configuration

**Prerequisites**: Java 21 JDK, Maven 3.9+, VS Code  
**Development**: `./mvnw spring-boot:run` (Spring DevTools enables hot reload on file changes)  
**Port**: Default 8080 (change in `application.properties` if needed)  
**Deployment**: Auto-deploys to GitHub Pages on push to `main`
