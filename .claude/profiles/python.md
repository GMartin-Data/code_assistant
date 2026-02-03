---
name: python
type: language
context: Python 3.10+
---

# Python

Profil pour le developpement Python moderne, oriente coaching de developpeurs.

## Conventions de nommage

### Regles PEP 8

| Element | Convention | Exemple |
|---------|------------|---------|
| Variables | `snake_case` | `user_count`, `is_valid` |
| Fonctions | `snake_case` | `calculate_total()`, `get_user_by_id()` |
| Classes | `PascalCase` | `UserManager`, `DataProcessor` |
| Constantes | `UPPER_SNAKE_CASE` | `MAX_RETRIES`, `DEFAULT_TIMEOUT` |
| Modules | `snake_case` | `data_loader.py`, `utils.py` |
| Packages | `lowercase` (sans underscores) | `mypackage`, `datatools` |
| Methodes privees | `_prefixe_underscore` | `_validate_input()` |
| Variables "privees" | `_prefixe_underscore` | `_internal_cache` |

### Bonnes pratiques

- Noms descriptifs : `user_email` plutot que `ue` ou `data`
- Eviter les noms a 1 lettre (sauf `i`, `j`, `k` pour index, `x`, `y` pour coordonnees)
- Pas de prefixes de type : `str_name` -> `name`
- Booleens : utiliser `is_`, `has_`, `can_` (`is_active`, `has_permission`)

## Structure de projet

### Structure recommandee (src layout)

```
mon_projet/
├── src/
│   └── mon_package/
│       ├── __init__.py
│       ├── core/
│       │   ├── __init__.py
│       │   └── models.py
│       ├── services/
│       │   ├── __init__.py
│       │   └── user_service.py
│       └── utils/
│           ├── __init__.py
│           └── helpers.py
├── tests/
│   ├── conftest.py
│   ├── unit/
│   │   └── test_models.py
│   └── integration/
│       └── test_user_service.py
├── pyproject.toml
├── uv.lock
├── .python-version
├── .gitignore
└── README.md
```

### Pourquoi src layout ?

- Isolation du namespace : evite les imports accidentels du code non-installe
- Testabilite : force l'installation du package pour les tests
- Distribution : structure prete pour publication PyPI

### Initialisation avec uv

```bash
# Application simple
uv init mon_projet

# Bibliotheque (avec src layout)
uv init --lib mon_package

# Package CLI
uv init --package mon_cli
```

## pyproject.toml

### Configuration complete

```toml
[project]
name = "mon-package"
version = "0.1.0"
description = "Description du projet"
readme = "README.md"
requires-python = ">=3.10"
license = { text = "MIT" }
authors = [{ name = "Nom", email = "email@example.com" }]
dependencies = [
    "httpx>=0.25.0",
    "pydantic>=2.0",
]

[dependency-groups]
dev = [
    "pytest>=8.0",
    "pytest-cov>=4.0",
    "mypy>=1.8",
    "ruff>=0.3",
]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.ruff]
line-length = 88
indent-width = 4
target-version = "py310"

[tool.ruff.lint]
select = [
    "E",      # pycodestyle errors
    "W",      # pycodestyle warnings
    "F",      # Pyflakes
    "I",      # isort
    "B",      # flake8-bugbear
    "C4",     # flake8-comprehensions
    "UP",     # pyupgrade
    "ARG",    # flake8-unused-arguments
    "SIM",    # flake8-simplify
]
ignore = ["E501"]  # line too long (gere par formatter)

[tool.ruff.format]
quote-style = "double"
indent-style = "space"

[tool.mypy]
python_version = "3.10"
strict = true
warn_return_any = true
warn_unused_ignores = true
disallow_untyped_defs = true

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = [
    "--import-mode=importlib",
    "-ra",
    "-q",
]
```

## Type hints

### Syntaxe moderne (Python 3.10+)

```python
# Types built-in (plus besoin de typing.List, typing.Dict)
def process_items(items: list[str]) -> dict[str, int]:
    return {item: len(item) for item in items}

# Union avec | (plus besoin de typing.Union)
def get_user(user_id: int) -> User | None:
    ...

# Optional = X | None
def greet(name: str | None = None) -> str:
    return f"Hello, {name or 'World'}"
```

### Patterns courants

```python
from typing import TypeAlias, Self, Callable
from collections.abc import Iterable, Sequence, Mapping

# Type alias pour lisibilite
UserId: TypeAlias = int
UserDict: TypeAlias = dict[str, str | int]

# Self pour methodes de classe (Python 3.11+)
class Builder:
    def with_name(self, name: str) -> Self:
        self.name = name
        return self

# Callable pour fonctions en parametre
def apply_transform(
    data: list[int],
    transform: Callable[[int], int]
) -> list[int]:
    return [transform(x) for x in data]

# Generics simplifies (Python 3.12+)
def first[T](items: Sequence[T]) -> T | None:
    return items[0] if items else None
```

### Validation runtime avec Pydantic

```python
from pydantic import BaseModel, Field, EmailStr

class UserCreate(BaseModel):
    name: str = Field(min_length=1, max_length=100)
    email: EmailStr
    age: int = Field(ge=0, le=150)

# Validation automatique
user = UserCreate(name="Alice", email="alice@example.com", age=30)
```

## Outils recommandes

### Stack moderne 2024-2025

| Outil | Role | Commande |
|-------|------|----------|
| **uv** | Gestionnaire packages/env | `uv sync`, `uv add` |
| **ruff** | Linter + formatter | `ruff check .`, `ruff format .` |
| **mypy** | Type checker | `mypy src/` |
| **pytest** | Testing | `pytest` |
| **pre-commit** | Hooks Git | `pre-commit run --all-files` |

### Configuration pre-commit

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.3.0
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.8.0
    hooks:
      - id: mypy
        additional_dependencies: [pydantic]
```

### Workflow quotidien

```bash
# Installer les dependances
uv sync

# Linting et formatage
ruff check . --fix
ruff format .

# Type checking
mypy src/

# Tests
pytest

# Tout d'un coup (via pre-commit)
pre-commit run --all-files
```

## Tests (pytest)

### Structure AAA (Arrange, Act, Assert)

```python
def test_user_creation_with_valid_data():
    # Arrange
    user_data = {"name": "Alice", "email": "alice@example.com"}

    # Act
    user = User.create(**user_data)

    # Assert
    assert user.name == "Alice"
    assert user.email == "alice@example.com"
    assert user.id is not None
```

### Fixtures

```python
# conftest.py
import pytest
from myapp.database import Database

@pytest.fixture
def db_connection():
    """Connexion DB pour chaque test."""
    db = Database.connect()
    yield db
    db.close()

@pytest.fixture(scope="module")
def test_user(db_connection):
    """Utilisateur de test reutilisable."""
    user = db_connection.create_user(name="Test User")
    yield user
    db_connection.delete_user(user.id)
```

### Parametrisation

```python
import pytest

@pytest.mark.parametrize("input_val,expected", [
    ("hello", 5),
    ("", 0),
    ("hello world", 11),
])
def test_string_length(input_val: str, expected: int):
    assert len(input_val) == expected

@pytest.mark.parametrize("email", [
    "invalid",
    "no@domain",
    "@nodomain.com",
])
def test_invalid_email_raises_error(email: str):
    with pytest.raises(ValueError):
        validate_email(email)
```

### Markers utiles

```python
import pytest

@pytest.mark.slow
def test_large_data_processing():
    ...

@pytest.mark.integration
def test_api_call():
    ...

@pytest.mark.skip(reason="Feature pas encore implementee")
def test_future_feature():
    ...

@pytest.mark.xfail(reason="Bug connu #123")
def test_known_bug():
    ...
```

### Couverture de code

```bash
# Avec rapport HTML
pytest --cov=src --cov-report=html

# Seuil minimum
pytest --cov=src --cov-fail-under=80
```

## Anti-patterns

| Anti-pattern | Probleme | Solution |
|--------------|----------|----------|
| Arguments mutables par defaut | Liste/dict partagee entre appels | `def f(items: list | None = None): items = items or []` |
| `except:` sans type | Capture tout, meme `KeyboardInterrupt` | `except ValueError:` ou `except Exception:` |
| `import *` | Pollution namespace, conflits | Imports explicites |
| Variables globales mutables | Etat imprevisible | Injection de dependances |
| Ignorer les warnings | Bugs caches | `warnings.filterwarnings("error")` en tests |
| Pas de `with` pour fichiers | Fuite de ressources | `with open(...) as f:` |
| `== True/False/None` | Style non-pythonique | `is True`, `is None`, ou juste `if value:` |
| Strings pour chemins | Problemes cross-platform | `pathlib.Path` |
| `print()` pour debug | Reste en production | `logging` module |
| Classes pour tout | Overhead inutile | Fonctions simples quand approprié |

### Exemples corriges

```python
# MAUVAIS: argument mutable par defaut
def add_item(item, items=[]):  # BUG: liste partagee!
    items.append(item)
    return items

# BON: None par defaut
def add_item(item: str, items: list[str] | None = None) -> list[str]:
    if items is None:
        items = []
    items.append(item)
    return items

# MAUVAIS: except nu
try:
    risky_operation()
except:
    pass  # Avale tout!

# BON: exception specifique
try:
    risky_operation()
except ValueError as e:
    logger.error(f"Validation failed: {e}")
    raise

# MAUVAIS: chemins en strings
file_path = "/home/user/data" + "/" + filename

# BON: pathlib
from pathlib import Path
file_path = Path.home() / "data" / filename
```

## Patterns recommandes

### Context managers

```python
from contextlib import contextmanager

@contextmanager
def timer(label: str):
    import time
    start = time.perf_counter()
    yield
    elapsed = time.perf_counter() - start
    print(f"{label}: {elapsed:.3f}s")

with timer("Data processing"):
    process_large_dataset()
```

### Dataclasses pour les donnees

```python
from dataclasses import dataclass, field
from datetime import datetime

@dataclass
class User:
    name: str
    email: str
    created_at: datetime = field(default_factory=datetime.now)
    tags: list[str] = field(default_factory=list)

    def __post_init__(self):
        self.email = self.email.lower()
```

### Enum pour les constantes

```python
from enum import Enum, auto

class Status(Enum):
    PENDING = auto()
    APPROVED = auto()
    REJECTED = auto()

def process_request(status: Status) -> str:
    match status:
        case Status.PENDING:
            return "En attente"
        case Status.APPROVED:
            return "Approuve"
        case Status.REJECTED:
            return "Rejete"
```

## Checklist avant PR

### Code quality

- [ ] Ruff passe sans erreurs (`ruff check .`)
- [ ] Code formate (`ruff format .`)
- [ ] Mypy passe (`mypy src/`)
- [ ] Tous les tests passent (`pytest`)
- [ ] Couverture >= 80% sur le nouveau code

### Conventions

- [ ] Type hints sur toutes les fonctions publiques
- [ ] Docstrings sur les modules/classes/fonctions publiques
- [ ] Nommage conforme PEP 8
- [ ] Pas d'imports inutilises
- [ ] Pas de `# type: ignore` injustifie

### Structure

- [ ] Pas de logique dans `__init__.py`
- [ ] Imports absolus (pas de `from . import`)
- [ ] Fonctions < 50 lignes (idealement < 20)
- [ ] Classes avec une seule responsabilite

### Tests

- [ ] Nouveaux tests pour nouveau code
- [ ] Tests parametres quand applicable
- [ ] Fixtures reutilisables dans `conftest.py`
- [ ] Pas de `sleep()` dans les tests

### Documentation

- [ ] README a jour si nouvelle fonctionnalite
- [ ] CHANGELOG mis a jour
- [ ] Docstrings format Google ou NumPy

## Ressources

- [PEP 8 - Style Guide](https://peps.python.org/pep-0008/)
- [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
- [Real Python Best Practices](https://realpython.com/tutorials/best-practices/)
- [Ruff Documentation](https://github.com/astral-sh/ruff)
- [uv Documentation](https://docs.astral.sh/uv/)
- [pytest Documentation](https://docs.pytest.org/)
- [The Little Book of Python Anti-Patterns](https://docs.quantifiedcode.com/python-anti-patterns/)
