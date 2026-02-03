---
name: typescript
type: language
context: TypeScript 5.x
---

# TypeScript

Profil pour le developpement TypeScript moderne, oriente coaching de developpeurs avances.

## Conventions de nommage

### Regles generales

| Element | Convention | Exemple |
|---------|------------|---------|
| Variables | `camelCase` | `userCount`, `isValid` |
| Fonctions | `camelCase` | `calculateTotal()`, `getUserById()` |
| Classes | `PascalCase` | `UserManager`, `DataProcessor` |
| Interfaces | `PascalCase` (sans prefixe I) | `User`, `ApiResponse` |
| Types | `PascalCase` | `UserId`, `HttpMethod` |
| Enums | `PascalCase` | `Status`, `Direction` |
| Constantes | `UPPER_SNAKE_CASE` ou `PascalCase` | `MAX_RETRIES`, `DefaultConfig` |
| Fichiers | `kebab-case` ou `camelCase` | `user-service.ts`, `userService.ts` |
| Generics | `T`, `K`, `V` ou noms descriptifs | `T`, `TData`, `TError`, `TResponse` |

### Bonnes pratiques de nommage

```typescript
// EVITER: prefixe I pour interfaces (convention Java obsolete)
interface IUser { ... }  // Non

// PREFERER: nom simple et descriptif
interface User { ... }   // Oui

// Generics: noms descriptifs pour lisibilite
// Acceptable pour types simples
function first<T>(items: T[]): T | undefined { ... }

// Preferable pour signatures complexes
function fetchData<TData, TError = Error>(
  url: string
): Promise<Result<TData, TError>> { ... }

// Booleens: utiliser is_, has_, can_, should_
const isActive: boolean;
const hasPermission: boolean;
const canEdit: boolean;
const shouldRefetch: boolean;
```

### Interface vs Type: quand utiliser quoi

```typescript
// INTERFACE: pour les objets, APIs, contrats publics
// - Extensible via declaration merging
// - Meilleurs messages d'erreur
// - Recommande par l'equipe TypeScript pour objets
interface User {
  id: string;
  name: string;
}

interface AdminUser extends User {
  permissions: string[];
}

// TYPE: pour unions, intersections, aliases, tuples
// - Plus flexible pour types complexes
// - Necessaire pour unions discriminees
type HttpMethod = 'GET' | 'POST' | 'PUT' | 'DELETE';
type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };
type Coordinates = [number, number];
type UserOrNull = User | null;

// Regle simple: "interface pour les formes d'objets, type pour tout le reste"
```

## Configuration tsconfig.json

### Configuration moderne recommandee (2024-2025)

```json
{
  "compilerOptions": {
    // Strictness maximale (non-negociable)
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "noImplicitThis": true,
    "useUnknownInCatchVariables": true,
    "noImplicitOverride": true,

    // Target moderne
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],

    // Module configuration
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "verbatimModuleSyntax": true,
    "esModuleInterop": true,
    "resolveJsonModule": true,

    // Code quality
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "allowUnreachableCode": false,
    "forceConsistentCasingInFileNames": true,
    "exactOptionalPropertyTypes": true,

    // Output
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "./dist",

    // Performance
    "incremental": true,
    "skipLibCheck": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### Configurations par contexte

```json
// Pour projets avec bundler (Vite, Webpack, etc.)
{
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "noEmit": true,
    "verbatimModuleSyntax": true
  }
}

// Pour bibliotheques
{
  "compilerOptions": {
    "declaration": true,
    "declarationMap": true,
    "composite": true
  }
}
```

### Options critiques expliquees

| Option | Effet | Pourquoi l'activer |
|--------|-------|-------------------|
| `strict` | Active toutes les verifications strictes | Base de securite type |
| `verbatimModuleSyntax` | Force `import type` pour types | Clarifie les imports, meilleur tree-shaking |
| `exactOptionalPropertyTypes` | `prop?: T` != `prop: T \| undefined` | Semantique correcte |
| `noImplicitOverride` | Force `override` keyword | Previent bugs de refactoring |
| `useUnknownInCatchVariables` | `catch (e)` -> `e: unknown` | Force gestion explicite des erreurs |

## Systeme de types

### Generics avances

```typescript
// Contraintes avec extends
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

// Valeurs par defaut pour generics
interface ApiResponse<TData, TError = Error> {
  data?: TData;
  error?: TError;
}

// Generics avec inference
function createPair<T>(first: T, second: T): [T, T] {
  return [first, second];
}
// Infere: createPair(1, 2) -> [number, number]

// Generic factory pattern
function createFactory<T>(constructor: new () => T): () => T {
  return () => new constructor();
}
```

### Conditional types

```typescript
// Syntax: T extends U ? X : Y
type IsString<T> = T extends string ? true : false;

// Extraction de types avec infer
type ReturnTypeOf<T> = T extends (...args: any[]) => infer R ? R : never;
type ArrayElement<T> = T extends (infer E)[] ? E : never;
type PromiseValue<T> = T extends Promise<infer V> ? V : T;

// Distributivite sur unions
type ToArray<T> = T extends any ? T[] : never;
type Result = ToArray<string | number>; // string[] | number[]

// Eviter la distributivite avec [T]
type ToArrayNonDist<T> = [T] extends [any] ? T[] : never;
type Result2 = ToArrayNonDist<string | number>; // (string | number)[]

// Pattern utile: Exclude et Extract
type OnlyStrings = Extract<string | number | boolean, string>; // string
type NoStrings = Exclude<string | number | boolean, string>; // number | boolean
```

### Template literal types

```typescript
// Construction de types string
type HttpMethod = 'GET' | 'POST' | 'PUT' | 'DELETE';
type Endpoint = '/users' | '/posts';
type Route = `${HttpMethod} ${Endpoint}`;
// 'GET /users' | 'GET /posts' | 'POST /users' | ...

// Event handlers
type EventName = 'click' | 'focus' | 'blur';
type Handler = `on${Capitalize<EventName>}`;
// 'onClick' | 'onFocus' | 'onBlur'

// Parsing de strings
type ExtractParams<T extends string> =
  T extends `${infer _Start}:${infer Param}/${infer Rest}`
    ? Param | ExtractParams<Rest>
    : T extends `${infer _Start}:${infer Param}`
      ? Param
      : never;

type Params = ExtractParams<'/users/:userId/posts/:postId'>;
// 'userId' | 'postId'
```

### Type narrowing et type guards

```typescript
// typeof guards (primitives)
function process(value: string | number) {
  if (typeof value === 'string') {
    return value.toUpperCase(); // value: string
  }
  return value.toFixed(2); // value: number
}

// instanceof guards (classes)
function handleError(error: Error | string) {
  if (error instanceof TypeError) {
    console.log(error.message); // error: TypeError
  }
}

// in operator (proprietes)
interface Dog { bark(): void; }
interface Cat { meow(): void; }

function speak(animal: Dog | Cat) {
  if ('bark' in animal) {
    animal.bark(); // animal: Dog
  }
}

// User-defined type guards (type predicates)
function isString(value: unknown): value is string {
  return typeof value === 'string';
}

// Assertion functions (TS 3.7+)
function assertIsString(value: unknown): asserts value is string {
  if (typeof value !== 'string') {
    throw new Error('Not a string');
  }
}
```

### satisfies operator (TS 4.9+)

```typescript
// Probleme: annotation de type perd la precision
const routes: Record<string, { path: string }> = {
  home: { path: '/' },
  about: { path: '/about' }
};
// routes.home.path est string, pas '/'

// Solution: satisfies preserve le type infere
const routes2 = {
  home: { path: '/' },
  about: { path: '/about' }
} satisfies Record<string, { path: string }>;
// routes2.home.path est '/' (literal type preserve)

// Validation sans perte de precision
type ColorMap = Record<string, [number, number, number] | string>;

const palette = {
  red: [255, 0, 0],
  green: '#00ff00',
  blue: [0, 0, 255]
} satisfies ColorMap;

palette.green.toUpperCase(); // OK! TypeScript sait que c'est string

// Exhaustiveness checking
type Status = 'pending' | 'success' | 'error';
const statusMessages = {
  pending: 'Loading...',
  success: 'Done!',
  error: 'Failed!'
} satisfies Record<Status, string>;
// Erreur si une cle manque!
```

### as const et const assertions

```typescript
// Sans as const: types elargis
const config = {
  api: 'https://api.example.com',
  timeout: 5000
};
// type: { api: string; timeout: number }

// Avec as const: types literals readonly
const config2 = {
  api: 'https://api.example.com',
  timeout: 5000
} as const;
// type: { readonly api: 'https://api.example.com'; readonly timeout: 5000 }

// Tuples avec as const
const point = [10, 20] as const;
// type: readonly [10, 20] (pas number[])

// Pattern enum-like sans enum
const HttpStatus = {
  OK: 200,
  NOT_FOUND: 404,
  SERVER_ERROR: 500
} as const;

type HttpStatusCode = typeof HttpStatus[keyof typeof HttpStatus];
// 200 | 404 | 500

// Combine avec satisfies pour validation + precision
const routes = {
  home: '/',
  about: '/about',
  contact: '/contact'
} as const satisfies Record<string, string>;
```

### Utility types essentiels

```typescript
// Transformation de proprietes
type User = { id: number; name: string; email: string };

type PartialUser = Partial<User>;        // Toutes optionnelles
type RequiredUser = Required<User>;      // Toutes requises
type ReadonlyUser = Readonly<User>;      // Toutes readonly

// Selection de proprietes
type UserPreview = Pick<User, 'id' | 'name'>;     // { id, name }
type UserWithoutEmail = Omit<User, 'email'>;      // { id, name }

// Record pour dictionnaires types
type UserById = Record<string, User>;
type StatusMessages = Record<'success' | 'error', string>;

// Extraction de types
type UserKeys = keyof User;                           // 'id' | 'name' | 'email'
type NameType = User['name'];                         // string
type FuncReturn = ReturnType<() => string>;           // string
type FuncParams = Parameters<(a: number) => void>;    // [number]

// Types conditionnels utiles
type NonNullableUser = NonNullable<User | null>;      // User
type StringKeys = Extract<keyof User, string>;        // 'id' | 'name' | 'email'

// Awaited pour unwrap promises (TS 4.5+)
type AwaitedData = Awaited<Promise<Promise<string>>>; // string
```

## Patterns idiomatiques

### Discriminated unions (tagged unions)

```typescript
// Pattern fondamental pour etats/resultats
type LoadingState = { status: 'loading' };
type SuccessState<T> = { status: 'success'; data: T };
type ErrorState = { status: 'error'; error: Error };

type AsyncState<T> = LoadingState | SuccessState<T> | ErrorState;

// Utilisation avec narrowing automatique
function render<T>(state: AsyncState<T>): string {
  switch (state.status) {
    case 'loading':
      return 'Loading...';
    case 'success':
      return `Data: ${state.data}`; // state.data accessible
    case 'error':
      return `Error: ${state.error.message}`; // state.error accessible
  }
}

// Exhaustiveness check avec never
function assertNever(x: never): never {
  throw new Error(`Unexpected value: ${x}`);
}

function handleState<T>(state: AsyncState<T>) {
  switch (state.status) {
    case 'loading': return;
    case 'success': return;
    case 'error': return;
    default: return assertNever(state); // Erreur si cas manquant
  }
}
```

### Result/Either pattern

```typescript
// Alternative aux exceptions pour erreurs attendues
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };

// Fonctions helpers
function ok<T>(value: T): Result<T, never> {
  return { ok: true, value };
}

function err<E>(error: E): Result<never, E> {
  return { ok: false, error };
}

// Utilisation
function divide(a: number, b: number): Result<number, string> {
  if (b === 0) return err('Division by zero');
  return ok(a / b);
}

const result = divide(10, 2);
if (result.ok) {
  console.log(result.value); // 5
} else {
  console.error(result.error);
}

// Chaining avec map/flatMap
function map<T, U, E>(result: Result<T, E>, fn: (t: T) => U): Result<U, E> {
  return result.ok ? ok(fn(result.value)) : result;
}
```

### Branded types (opaque types)

```typescript
// Probleme: types structurellement identiques sont interchangeables
type UserId = string;
type PostId = string;

function getUser(id: UserId) { ... }
const postId: PostId = 'post-123';
getUser(postId); // Compile! Mais c'est un bug.

// Solution: branded types
type Brand<K, T> = K & { readonly __brand: T };

type UserId = Brand<string, 'UserId'>;
type PostId = Brand<string, 'PostId'>;

// Factory functions pour creer des valeurs brandees
function createUserId(id: string): UserId {
  return id as UserId;
}

function createPostId(id: string): PostId {
  return id as PostId;
}

// Maintenant TypeScript refuse le melange
const userId = createUserId('user-123');
const postId = createPostId('post-456');
getUser(userId); // OK
getUser(postId); // Erreur de type!

// Cas d'usage: validation
type Email = Brand<string, 'Email'>;
type PositiveNumber = Brand<number, 'PositiveNumber'>;

function validateEmail(input: string): Email | null {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(input) ? (input as Email) : null;
}
```

### Builder pattern type

```typescript
// Builder avec inference de types
class QueryBuilder<T extends object = {}> {
  private query: T;

  constructor(query: T = {} as T) {
    this.query = query;
  }

  where<K extends string, V>(
    key: K,
    value: V
  ): QueryBuilder<T & { [P in K]: V }> {
    return new QueryBuilder({ ...this.query, [key]: value } as any);
  }

  build(): T {
    return this.query;
  }
}

// Usage avec inference complete
const query = new QueryBuilder()
  .where('name', 'Alice')
  .where('age', 30)
  .where('active', true)
  .build();

// type: { name: string; age: number; active: boolean }
```

### Patterns pour API responses

```typescript
// Type-safe API client
interface ApiEndpoints {
  '/users': { GET: User[]; POST: User };
  '/users/:id': { GET: User; PUT: User; DELETE: void };
  '/posts': { GET: Post[] };
}

type HttpMethod = 'GET' | 'POST' | 'PUT' | 'DELETE';

async function api<
  Path extends keyof ApiEndpoints,
  Method extends keyof ApiEndpoints[Path]
>(
  path: Path,
  method: Method
): Promise<ApiEndpoints[Path][Method]> {
  const response = await fetch(path, { method: method as string });
  return response.json();
}

// Usage type-safe
const users = await api('/users', 'GET'); // User[]
const newUser = await api('/users', 'POST'); // User
```

## Anti-patterns

### any abuse

```typescript
// MAUVAIS: any partout
function process(data: any): any {
  return data.foo.bar; // Aucune verification!
}

// BON: types specifiques ou unknown
function process(data: unknown): string {
  if (typeof data === 'object' && data !== null && 'foo' in data) {
    // Narrowing explicite
  }
  throw new Error('Invalid data');
}

// Alternatives a any:
// - unknown: pour donnees inconnues (force le narrowing)
// - never: pour cas impossibles
// - generics: pour code reutilisable
// - union types: pour valeurs limitees
```

### Type assertions excessives (as)

```typescript
// MAUVAIS: assertion sans verification
const user = response.data as User; // Dangereux!
user.name.toUpperCase(); // Runtime error si null

// BON: validation avec type guard
function isUser(data: unknown): data is User {
  return (
    typeof data === 'object' &&
    data !== null &&
    'name' in data &&
    typeof (data as any).name === 'string'
  );
}

if (isUser(response.data)) {
  response.data.name.toUpperCase(); // Safe
}

// BON: avec satisfies pour validation compile-time
const config = {
  host: 'localhost',
  port: 3000
} satisfies ServerConfig; // Valide sans assertion
```

### Non-null assertion abuse (!)

```typescript
// MAUVAIS: ! cache les bugs
function getUser(id: string) {
  const user = users.find(u => u.id === id);
  return user!.name; // Runtime error si user undefined
}

// BON: gestion explicite
function getUser(id: string): string | undefined {
  const user = users.find(u => u.id === id);
  return user?.name;
}

// BON: avec early return
function getUser(id: string): string {
  const user = users.find(u => u.id === id);
  if (!user) {
    throw new Error(`User ${id} not found`);
  }
  return user.name;
}
```

### Enums mal utilises

```typescript
// PROBLEMATIQUE: enums numeriques
enum Status {
  Active,    // 0
  Inactive,  // 1
  Pending    // 2
}
// Problemes: valeurs magiques, pas de reverse mapping safe

// MIEUX: string enums (si enum necessaire)
enum Status {
  Active = 'ACTIVE',
  Inactive = 'INACTIVE',
  Pending = 'PENDING'
}

// PREFERE: union types (plus idiomatique TypeScript)
type Status = 'active' | 'inactive' | 'pending';

// PREFERE: as const pour valeurs avec namespace
const Status = {
  Active: 'active',
  Inactive: 'inactive',
  Pending: 'pending'
} as const;

type Status = typeof Status[keyof typeof Status];
```

### Ignorer les erreurs TypeScript

```typescript
// MAUVAIS: suppression d'erreurs
// @ts-ignore
const x = problematicFunction();

// @ts-expect-error sans explication
doSomethingWrong();

// BON: si vraiment necessaire, expliquer pourquoi
// @ts-expect-error - Library types incorrect, see issue #123
const result = legacyFunction();

// MIEUX: fixer le vrai probleme
// - Ajouter des types manquants
// - Creer des type guards
// - Contribuer des @types
```

### Tableau des anti-patterns

| Anti-pattern | Risque | Solution |
|--------------|--------|----------|
| `any` partout | Perte de type safety | `unknown` + narrowing |
| `as Type` sans verification | Runtime errors | Type guards, validation |
| `value!` systematique | Null pointer exceptions | Optional chaining, checks |
| `// @ts-ignore` | Bugs caches | Fixer les vrais problemes |
| Enums numeriques | Valeurs magiques | Union types ou `as const` |
| Types trop larges | Manque de precision | Types specifiques |
| Nesting excessif de utility types | Illisibilite | Types intermediaires nommes |

## Outils modernes

### Stack recommandee 2024-2025

| Outil | Role | Installation |
|-------|------|--------------|
| **TypeScript** | Compilateur | `npm i -D typescript` |
| **tsx** | Execution directe TS | `npm i -D tsx` |
| **typescript-eslint** | Linting type-aware | `npm i -D @typescript-eslint/...` |
| **Biome** | Linter + formatter (alternative) | `npm i -D @biomejs/biome` |
| **Vitest** | Tests avec support TS natif | `npm i -D vitest` |

### ESLint avec typescript-eslint

```javascript
// eslint.config.js (flat config)
import eslint from '@eslint/js';
import tseslint from 'typescript-eslint';

export default tseslint.config(
  eslint.configs.recommended,
  ...tseslint.configs.strictTypeChecked,
  ...tseslint.configs.stylisticTypeChecked,
  {
    languageOptions: {
      parserOptions: {
        project: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
    rules: {
      '@typescript-eslint/no-unused-vars': ['error', {
        argsIgnorePattern: '^_'
      }],
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/no-unsafe-assignment': 'error',
      '@typescript-eslint/no-unsafe-call': 'error',
      '@typescript-eslint/no-floating-promises': 'error',
      '@typescript-eslint/consistent-type-imports': 'error',
    },
  }
);
```

### Biome (alternative tout-en-un)

```json
// biome.json
{
  "$schema": "https://biomejs.dev/schemas/1.9.0/schema.json",
  "organizeImports": { "enabled": true },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true,
      "suspicious": {
        "noExplicitAny": "error"
      },
      "style": {
        "useConst": "error"
      }
    }
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "single",
      "semicolons": "always"
    }
  }
}
```

### tsx pour execution directe

```bash
# Execution directe sans compilation
npx tsx src/script.ts

# Watch mode
npx tsx watch src/server.ts

# REPL
npx tsx

# Dans package.json
{
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "start": "tsx src/index.ts"
  }
}
```

## Interop JavaScript

### Declaration files (.d.ts)

```typescript
// types/my-library.d.ts
declare module 'my-untyped-library' {
  export function doSomething(input: string): number;
  export interface Config {
    debug: boolean;
    timeout: number;
  }
  export default function main(config: Config): void;
}

// Augmentation de types existants
declare module 'express' {
  interface Request {
    user?: { id: string; role: string };
  }
}

// Types globaux
declare global {
  interface Window {
    myApp: { version: string };
  }
}
```

### @types packages

```bash
# Installation des types pour bibliotheques JS
npm i -D @types/node @types/express @types/lodash

# Verifier si types existent
npm search @types/library-name

# Si pas de @types, creer fichier .d.ts local
```

### JSDoc pour typage graduel

```javascript
// JavaScript avec JSDoc = type checking sans .ts

/**
 * @param {string} name
 * @param {number} age
 * @returns {{ name: string, age: number, createdAt: Date }}
 */
function createUser(name, age) {
  return { name, age, createdAt: new Date() };
}

/**
 * @typedef {Object} User
 * @property {string} id
 * @property {string} name
 * @property {string} email
 */

/**
 * @type {User[]}
 */
const users = [];

/**
 * Generic avec JSDoc
 * @template T
 * @param {T[]} arr
 * @returns {T | undefined}
 */
function first(arr) {
  return arr[0];
}

// Activer checking: // @ts-check en debut de fichier
// Ou dans tsconfig: "checkJs": true
```

## Checklist avant PR

### Type safety

- [ ] Aucun `any` explicite (ou justifie en commentaire)
- [ ] Pas de `// @ts-ignore` ou `@ts-expect-error` non justifie
- [ ] Pas d'assertion `as` sans validation prealable
- [ ] Pas de `!` (non-null assertion) injustifie
- [ ] `strict: true` dans tsconfig.json

### Types et interfaces

- [ ] Types exportes pour APIs publiques
- [ ] Generics avec contraintes appropriees
- [ ] Discriminated unions pour etats multiples
- [ ] Utility types utilises quand approprie (Partial, Pick, etc.)

### Conventions

- [ ] Nommage PascalCase pour types/interfaces
- [ ] Pas de prefixe `I` pour interfaces
- [ ] `import type` pour imports de types uniquement
- [ ] Types complexes decomposes en types nommes

### Qualite de code

- [ ] ESLint/Biome passe sans erreurs
- [ ] Pas de `console.log` restants
- [ ] Fonctions < 50 lignes
- [ ] Types documentes pour APIs publiques

### Tests

- [ ] Tests types avec `expectTypeOf` ou `@ts-expect-error`
- [ ] Cas limites testes (null, undefined, arrays vides)
- [ ] Types d'erreur verifies

## Ressources

### Documentation officielle

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/)
- [TSConfig Reference](https://www.typescriptlang.org/tsconfig/)
- [TypeScript Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/overview.html)

### Guides de style

- [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)
- [TypeScript Deep Dive](https://basarat.gitbook.io/typescript/)
- [Total TypeScript](https://www.totaltypescript.com/)

### Outils

- [typescript-eslint](https://typescript-eslint.io/)
- [Biome](https://biomejs.dev/)
- [tsx](https://tsx.is/)

### Blogs et articles

- [2ality - TypeScript](https://2ality.com/index.html)
- [Matt Pocock's Tips](https://www.totaltypescript.com/tips)
- [Type Challenges](https://github.com/type-challenges/type-challenges)
