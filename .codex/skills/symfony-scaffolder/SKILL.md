---
name: symfony-scaffolder
description: "Scaffold production-ready Symfony bundles with modern PHP. Triggers: scaffold bundle, create Symfony bundle, bootstrap bundle, generate bundle, Doctrine entity, repository, Symfony 7.4 LTS, Symfony 8, PHPUnit, bundle skeleton, console command, API controller."
---

# symfony-scaffolder

> **Maintenance:** Keep [`.claude/skills/symfony-scaffolder/SKILL.md`](.claude/skills/symfony-scaffolder/SKILL.md) and [`.codex/skills/symfony-scaffolder/SKILL.md`](.codex/skills/symfony-scaffolder/SKILL.md) identical; edit one and copy to the other so Claude Code and Codex stay aligned.

## Purpose

Scaffolds production-ready Symfony bundles (see **Target baseline** below) with modern PHP, generating controllers, entities, services, tests, and full configuration from a single command.

## Target baseline

Before scaffolding, confirm what the host app uses:

| Baseline | Symfony | PHP (minimum) | Typical use |
|----------|---------|----------------|-------------|
| **LTS** | **7.4 LTS** | **8.2+** | Long-lived apps; align generated code with `composer.json` |
| **Current** | **8.x** | **8.4+** | New greenfield per [Symfony releases](https://symfony.com/releases) |

Default assumptions in examples work for **both** branches unless noted (attributes, DI, PHPUnit). For Symfony **8** projects, treat **PHP 8.4** as the floor; optional language features from 8.4+ are additive. Patterns below use **PHP 8.2+** syntax; use 8.4 features (e.g. property hooks) only when the chosen baseline allows.

## When to Use This Skill

This skill should be used when:
- Bootstrapping a new reusable Symfony bundle from scratch
- Creating a domain module within a monorepo that must integrate cleanly into an existing Symfony application
- Generating a feature package with consistent architecture across bundle boundaries
- Eliminating boilerplate setup time for Symfony bundle development
- Enforcing Symfony 7.4 LTS or Symfony 8 conventions and current PHP idioms across a team

TRIGGER when: user asks to scaffold, create, generate, or bootstrap a Symfony bundle, or requests a new bundle structure.

## Core Capabilities

1. **Bundle Skeleton Generation** - Generates a complete bundle skeleton with correct PSR-4 namespacing and directory layout
2. **Controller Scaffolding** - Scaffolds controllers using `#[Route]` attributes, typed request/response handling, and service injection via constructor promotion
3. **Entity & Repository Creation** - Creates Doctrine entities with `#[ORM\Entity]`, `#[ORM\Column]` attributes, typed properties, and matching repository classes
4. **Service Wiring** - Produces service classes wired via `services.yaml` or PHP-based DI configuration with autowiring enabled
5. **Optional Components** - Generates form types, event listeners/subscribers, and console commands as optional scaffold components
6. **Test Stubs** - Emits PHPUnit test stubs for each generated class, including unit and functional test skeletons (or fewer units if the user prefers API functional tests only — see **Important Rules**)
7. **Bundle Configuration** - Outputs `config/`, `DependencyInjection/`, and `Resources/` structure following Symfony bundle best practices
8. **Modern PHP** - Applies `readonly` classes for services and value objects, backed enums for state/type fields, and named arguments where clarity improves

## Bundle Structure

When invoked, generate the following directory structure (adapt based on user requirements):

```
src/
  BundleNameBundle/
    BundleNameBundle.php
    DependencyInjection/
      BundleNameExtension.php
      Configuration.php
    Controller/
      ExampleController.php
    Entity/
      Example.php
    Repository/
      ExampleRepository.php
    Service/
      ExampleService.php
    Form/
      ExampleType.php
    EventListener/
      ExampleListener.php
    Command/
      ExampleCommand.php
    Resources/
      config/
        services.yaml
        routes.yaml
    Tests/
      Unit/
        Service/
          ExampleServiceTest.php
      Functional/
        Controller/
          ExampleControllerTest.php
```

## Code Conventions

Apply these conventions to all generated code:

### Entity vs DTO mutability

- **Entities** (Doctrine): keep **mutable** (no `readonly` class); the ORM hydrates and mutates lifecycle state.
- **DTOs / value objects**: prefer **`final readonly`** (or `readonly class`) with constructor promotion.

### Doctrine ORM / DBAL

- Prefer **attribute** mapping exclusively for new code.
- For column types, string literals like `type: 'integer'` are fine; **ORM 3 / DBAL 4** teams may prefer `Types::INTEGER` (or equivalent) for consistency — match the host project.
- Use **native parameter binding** in query builders (`setParameter` with enum cases, Uuid objects, etc.) as appropriate.

### PHP patterns (8.2+; 8.4+ on Symfony 8)

```php
// Constructor promotion with readonly
final readonly class ExampleService
{
    public function __construct(
        private ExampleRepository $repository,
        private LoggerInterface $logger,
    ) {}
}

// Backed enums for state fields
enum ExampleStatus: string
{
    case Active = 'active';
    case Inactive = 'inactive';
    case Archived = 'archived';
}

// Typed properties on entities (mutable; not readonly)
#[ORM\Entity(repositoryClass: ExampleRepository::class)]
#[ORM\Table(name: 'examples')]
class Example
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column(type: 'integer')]
    private ?int $id = null;

    #[ORM\Column(length: 255)]
    private string $name;

    #[ORM\Column(enumType: ExampleStatus::class)]
    private ExampleStatus $status = ExampleStatus::Active;
}
```

### Controller Pattern

Class-level route `name: 'example_'` is a **prefix**. Method-level `name: 'index'` produces the **full** route name `example_index` (prefix + child). Use that full name in `redirectToRoute('example_index')`, `generateUrl`, and tests.

```php
#[Route('/example', name: 'example_')]
final class ExampleController extends AbstractController
{
    public function __construct(
        private readonly ExampleService $service,
    ) {}

    #[Route('/', name: 'index', methods: ['GET'])]
    public function index(): Response
    {
        $items = $this->service->findAll();

        return $this->render('@BundleName/example/index.html.twig', [
            'items' => $items,
        ]);
    }

    #[Route('/new', name: 'new', methods: ['GET', 'POST'])]
    public function new(Request $request): Response
    {
        $form = $this->createForm(ExampleType::class);
        $form->handleRequest($request);

        if ($form->isSubmitted() && $form->isValid()) {
            $this->service->create($form->getData());

            return $this->redirectToRoute('example_index');
        }

        return $this->render('@BundleName/example/new.html.twig', [
            'form' => $form,
        ]);
    }
}
```

Do **not** mark controller classes `readonly`; only dependencies promoted as `private readonly` fields.

### Optional API-focused patterns

When scaffolding **JSON / API** surfaces (optional; ask the user):

- **Request DTOs:** `#[MapRequestPayload]` / `#[MapQueryString]` on action arguments (Symfony 6.3+; same idea in 7/8).
- **Responses:** `JsonResponse` or Serializer + `serialize()` with explicit groups.
- **Authorization:** `#[IsGranted('ROLE_...')]` (or attribute equivalents) on class or action for mutating routes.
- **Single action:** invokable controller — `#[Route(...)]` on `__invoke(): Response` — common for small API endpoints.

Link: [Mapping the payload](https://symfony.com/doc/current/controller.html#mapping-the-payload) in Symfony docs.

### Repository Pattern

```php
/**
 * @extends ServiceEntityRepository<Example>
 */
class ExampleRepository extends ServiceEntityRepository
{
    public function __construct(ManagerRegistry $registry)
    {
        parent::__construct($registry, Example::class);
    }

    /** @return Example[] */
    public function findActive(): array
    {
        return $this->createQueryBuilder('e')
            ->andWhere('e.status = :status')
            ->setParameter('status', ExampleStatus::Active)
            ->orderBy('e.name', 'ASC')
            ->getQuery()
            ->getResult();
    }
}
```

Keep **`@extends` / `@return`** template PHPDoc where PHP cannot express generics.

### Bundle Extension Pattern

```php
final class BundleNameExtension extends Extension
{
    public function load(array $configs, ContainerBuilder $container): void
    {
        $configuration = new Configuration();
        $config = $this->processConfiguration($configuration, $configs);

        $loader = new YamlFileLoader(
            $container,
            new FileLocator(__DIR__ . '/../Resources/config'),
        );
        $loader->load('services.yaml');
    }
}
```

### Console Command Pattern

```php
#[AsCommand(
    name: 'app:example',
    description: 'Example command description',
)]
final class ExampleCommand extends Command
{
    public function __construct(
        private readonly ExampleService $service,
    ) {
        parent::__construct();
    }

    protected function configure(): void
    {
        $this->addArgument('name', InputArgument::REQUIRED, 'The example name');
    }

    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        $io = new SymfonyStyle($input, $output);
        $name = $input->getArgument('name');

        $this->service->process(name: $name);

        $io->success('Operation completed successfully.');

        return Command::SUCCESS;
    }
}
```

Alternatively, teams may use **autowiring with no custom constructor** and inject dependencies via **`execute()` method arguments** (Symfony-supported) for thin commands.

### Test Pattern

Prefer **test doubles or a small test factory** for domain objects. Do not assume `new Example()` with no arguments stays valid once the entity gains required constructor or invariants.

```php
final class ExampleServiceTest extends TestCase
{
    private ExampleService $service;
    private ExampleRepository&MockObject $repository;

    protected function setUp(): void
    {
        $this->repository = $this->createMock(ExampleRepository::class);
        $logger = $this->createMock(LoggerInterface::class);

        $this->service = new ExampleService(
            repository: $this->repository,
            logger: $logger,
        );
    }

    public function testFindAllReturnsActiveItems(): void
    {
        // Use mocks, stubs, or Example::forTest(...) / Tests\Support\ExampleFactory — not bare new Example()
        // unless the entity truly has a stable, documented test constructor.
        $one = $this->createMock(Example::class);
        $expected = [$one];
        $this->repository
            ->expects($this->once())
            ->method('findActive')
            ->willReturn($expected);

        $result = $this->service->findAll();

        $this->assertSame($expected, $result);
    }
}
```

## Workflow

When scaffolding a bundle:

1. **Gather requirements** - Ask for **target baseline** (Symfony 7.4 LTS vs 8.x / PHP floor), bundle name, entity names, and which optional components to include (forms, commands, listeners, **API** vs Twig)
2. **Validate naming** - Ensure bundle name follows Symfony naming conventions (`XxxBundle`)
3. **Generate skeleton** - Create directory structure and all base files
4. **Wire dependencies** - Configure `services.yaml` with autowiring and `routes.yaml` with attribute-based routing (document full route names = class prefix + method name)
5. **Generate tests** - Create PHPUnit test stubs for each generated class by default; omit redundant unit stubs if the user standardizes on **functional API tests** only
6. **Provide next steps** - List remaining manual configuration (database migration, bundle registration if not using Flex)

## Important Rules

- Always use `final` on classes that are not designed for inheritance
- Always use `readonly` on **service** classes and **value objects** — not on Doctrine entities
- Always use constructor promotion — never manual property assignment in constructors (except where frameworks require base `parent::__construct` patterns)
- Always use **PHP attributes** for routing and Doctrine mapping instead of annotations or YAML mapping for new code
- Always use typed properties — never untyped or `mixed` unless genuinely needed
- Always use backed enums for status/type fields — never string constants
- **Default:** generate matching test files for each class; **allow skipping** duplicate unit coverage when the user relies on functional tests for API bundles
- Never generate `AbstractController` usage without `#[Route]` attributes
- **Minimize** redundant `@var` when native types and generics-capable tools suffice; **keep** PHPDoc for **generics** (`@extends ServiceEntityRepository<Example>`, `Collection<T>`, etc.) where PHP cannot express them
- Never use `array` as a return type when a typed list shape or `Generator` is more precise (use PHPDoc list shapes where needed)

## Phase 2 checklist (optional)

For broader production hardening, mention or scaffold only when asked:

- **Messenger** messages and handlers
- **Validator** constraints on DTOs / payloads
- Explicit **`routes.yaml`** import of `../Controller` with `type: attribute`
- **Deprecation** policy (trigger_deprecation, package versioning)
- **PHPStan / Psalm** level and baseline; **Rector** with a Symfony ruleset
