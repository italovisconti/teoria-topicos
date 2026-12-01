> [!NOTE] Sobre esta unidad
> Esta clase está basada en el Capítulo 10 del libro *"Dependency Injection Principles, Practices, and Patterns"* (Mark Seemann y Steven van Deursen, 2019). El enfoque consiste en aplicar **AOP** *Aspect-Oriented Programming* **mediante diseño SOLID**, integrando genéricos, composición y el patrón Decorator ya vistos en el curso sin depender de herramientas de *weaving* oculto.
>
> **Prerrequisitos recomendados:** [Unidad V - Programación Genérica](Unidad%20V%20-%20Programacion%20Generica.md) y [Patrón Decorator](Patrones/Decorator.md).

## Objetivos de Aprendizaje

Al finalizar esta unidad, serás capaz de:

- Comprender qué es la programación orientada a aspectos y qué problema resuelve
- Distinguir entre el enfoque basado en herramientas (*weaving*) y el enfoque basado en diseño SOLID
- Aplicar los principios SOLID para diseñar código cohesivo y extensible
- Identificar cuándo favorecer la composición sobre la herencia
- Aplicar refactorizaciones progresivas (CQS, ISP, Parameter Objects) para lograr diseños compatibles con AOP
- Implementar *Cross-Cutting Concerns* usando el patrón Decorator y componerlos en el *Composition Root*

---

## 1. ¿Qué es la Programación Orientada a Aspectos?

Imagina que necesitas que toda tu aplicación registre (*log*) cada vez que una operación comienza, termina con éxito o falla, y además verifique permisos y maneje transacciones de base de datos. Si escribes esas instrucciones al principio y al final de cada método —cuidando también cada retorno anticipado (*early return*) y cada excepción—, el código de negocio queda sepultado bajo infraestructura repetida.

La **AOP** es un paradigma que busca separar esas preocupaciones transversales de la lógica de negocio central, reduciendo la duplicación de código y el acoplamiento.

### La Cocina Profesional

Imagina la diferencia entre cocinar en casa y trabajar en una cocina profesional:

En casa haces todo tú mismo, buscas ingredientes mientras cocinas, tienes interrupciones constantes y resulta difícil escalar cuando llegan muchos invitados. En cambio, en una cocina profesional cada estación tiene su especialista, todo está preparado de antemano (*mise en place*), el flujo de trabajo está optimizado y es sencillo agregar más personal si hace falta.

**En el código ocurre lo mismo**: cuando cada método hace "de todo" (logging, seguridad, transacciones, lógica de negocio), el sistema se vuelve frágil. AOP equivale a organizar una cocina profesional: **cada aspecto tiene su lugar dedicado**.

### Cross-Cutting Concerns (Preocupaciones Transversales)

Son funcionalidades de infraestructura o soporte que "atraviesan" múltiples módulos de la aplicación:

- **Seguridad** (autenticación y autorización)
- **Auditoría** (registro o *logging* de operaciones)
- **Transacciones** (*begin*, *commit* y *rollback*)
- **Caché** (almacenamiento temporal de resultados)
- **Validación** (verificación de reglas e invariantes)
- **Circuit Breaker** (manejo de fallos en servicios externos)

### El Problema: Código Repetitivo

```typescript
class ProductService {
  deleteProduct(id: string): void {
    this.logger.log(`Deleting product ${id}`); // Auditoría
    this.checkPermissions();                   // Seguridad

    try {
      this.repository.delete(id);
      this.breaker.succeed();                  // Circuit Breaker
    } catch (error) {
      this.breaker.trip(error);                // Circuit Breaker
      throw error;
    }
  }

  insertProduct(product: Product): void {
    this.logger.log(`Inserting product`);      // Auditoría (REPETIDO)
    this.checkPermissions();                   // Seguridad (REPETIDO)

    try {
      this.repository.insert(product);
      this.breaker.succeed();                  // Circuit Breaker (REPETIDO)
    } catch (error) {
      this.breaker.trip(error);                // Circuit Breaker (REPETIDO)
      throw error;
    }
  }

  // ... más métodos con el MISMO patrón repetido
}
```

> [!WARNING] Violación del principio DRY
> El principio **DRY** (*Don't Repeat Yourself*) se rompe aquí: cada aspecto está duplicado en múltiples métodos y la lógica de negocio queda "ensuciada" con detalles técnicos, lo que dificulta su lectura, prueba y mantenimiento.

### Tres formas de aplicar AOP

Existen tres maneras principales de llevar AOP a un proyecto:

| Enfoque | Cómo funciona | Ventaja principal | Límite principal |
| --- | --- | --- | --- |
| **SOLID (AOP por diseño)** | Decorators explícitos sobre abstracciones genéricas en el *Composition Root* | Sin herramientas extra; verificable al compilar y fácil de depurar | Difícil de introducir de golpe en sistemas *legacy* muy acoplados |
| **Intercepción dinámica** (*Dynamic Interception*) | *Proxies* generados en tiempo de ejecución sobre interfaces | Fácil de añadir a sistemas existentes que ya usan interfaces | Pierde seguridad de tipos en compilación y acopla a una librería |
| ***Weaving* en compilación** (*Compile-time Weaving*) | Modifica el código compilado tras compilar (ej. AspectJ, *IL weaving*) | Funciona incluso sin interfaces en código *legacy* | Impide probar una clase sin el aspecto tejido (antítesis de **DI**) |

Si alguna vez encuentras la terminología clásica de AOP en literatura o frameworks, así se traduce al enfoque por diseño que usarás en esta unidad:

| Término clásico de AOP | Significado general | Equivalente con SOLID + Decorator |
| --- | --- | --- |
| **Join-point** | Punto de ejecución donde se puede insertar lógica | La llamada al método `execute()` de una interfaz |
| **Point-cut** | Criterio que selecciona a qué operaciones se aplica | Los tipos o interfaces concretas envueltas (ej. `ICommandService<T>`) |
| **Advice** | La lógica transversal que se ejecuta antes, después o alrededor | El cuerpo del método `execute()` dentro de cada `Decorator` |
| **Weaving** | El proceso de enlazar los aspectos con el código base | La composición explícita de decoradores en el *Composition Root* |

> [!NOTE] Patrón Decorator (GoF) vs. decoradores `@` de TypeScript
> En TypeScript existen los decoradores de sintaxis (`@Log()`, `@Injectable()`), que son metadatos o *wrappers* aplicados sobre clases y métodos en tiempo de definición. En esta unidad usamos el **Patrón Decorator (GoF)** basado en composición de interfaces (`ICommandService<T>`), porque permite inyectar dependencias por constructor, apilar capas explícitamente en el *Composition Root* y mantener un tipado estricto sin activar opciones experimentales del compilador.

---

## 2. Los Principios SOLID en Profundidad

<img src="assets/SOLID/00-solid-intro-jenga.webp" width="600" alt="Principios SOLID representados como bloques de Jenga">

Antes de refactorizar hacia AOP, es indispensable dominar los principios SOLID. Estos principios son la **base** que permite aplicar AOP mediante diseño limpio.

### 2.1 Single Responsibility Principle (SRP)

<img src="assets/SOLID/01-solid-srp-responsabilidad-unica.webp" width="600" alt="Single Responsibility Principle">

> *"Una clase debe tener una, y solo una, razón para cambiar."*
> — Robert C. Martin

Este principio está ligado a la **cohesión**. Una clase cohesiva agrupa funcionalidades que están **funcionalmente relacionadas** y trabajan juntas hacia un objetivo común. Si puedes mover parte de una clase a otra sin romper su propósito, probablemente tienes **baja cohesión**. En diseño de software buscamos **alta cohesión**.

#### Violación del SRP

```typescript
class UserService {
  constructor(
    private db: Database,
    private emailClient: EmailClient,
    private logger: Logger
  ) {}

  createUser(name: string, email: string): User {
    // Razón 1: Reglas de creación de usuarios
    const user = new User(name, email);
    // Razón 2: Persistencia
    this.db.query(`INSERT INTO users VALUES (?, ?)`, [name, email]);
    // Razón 3: Notificaciones
    this.emailClient.send(email, "Welcome!", "Thanks for joining");
    // Razón 4: Logging
    this.logger.info(`User created: ${email}`);
    return user;
  }
}
```

**Problema**: Esta clase tiene **4 razones para cambiar**:
1. Cambios en reglas de negocio de usuarios
2. Cambios en cómo se persiste (otro **ORM** *Object-Relational Mapping* u otra base de datos)
3. Cambios en cómo se envían los correos electrónicos
4. Cambios en cómo se realiza el registro (*logging*)

#### Aplicando SRP

```typescript
// Cada clase tiene UNA responsabilidad
class UserFactory {
  create(name: string, email: string): User {
    return new User(name, email);
  }
}

class UserRepository {
  constructor(private db: Database) {}

  save(user: User): void {
    this.db.query(`INSERT INTO users VALUES (?, ?)`, [user.name, user.email]);
  }
}

class WelcomeEmailSender {
  constructor(private emailClient: EmailClient) {}

  send(user: User): void {
    this.emailClient.send(user.email, "Welcome!", "Thanks for joining");
  }
}

// Orquestador (también tiene una sola responsabilidad: coordinar el flujo)
class CreateUserHandler {
  constructor(
    private factory: UserFactory,
    private repository: UserRepository,
    private welcomeSender: WelcomeEmailSender
  ) {}

  execute(name: string, email: string): User {
    const user = this.factory.create(name, email);
    this.repository.save(user);
    this.welcomeSender.send(user);
    return user;
  }
}
```

El concepto de **Handler** se irá haciendo cada vez más familiar. Un *Handler* encapsula la **lógica de coordinación** de una operación específica de negocio:

- Procesa un tipo concreto de comando o consulta mediante un método uniforme como `execute()`.
- Recibe sus colaboradores por constructor (en este primer paso son clases concretas; más adelante, al aplicar **DIP**, dependerá de abstracciones).
- Separa la orquestación del caso de uso de las preocupaciones transversales como el *logging* o las transacciones.

#### Mini-ejercicio SRP

Identifica las **razones para cambiar** en esta clase y propón una separación de responsabilidades:

```typescript
class InvoiceProcessor {
  processMonthlyInvoice(clientId: string): void {
    const items = this.db.query(`SELECT * FROM billable_items WHERE client_id = ?`, [clientId]);
    const subtotal = items.reduce((acc, item) => acc + item.price, 0);
    const tax = subtotal * 0.16;
    const pdf = this.pdfEngine.render(`<h1>Factura</h1><p>Total: ${subtotal + tax}</p>`);
    this.emailClient.send("billing@company.com", "Factura mensual", pdf);
    this.logger.info(`Invoice processed for ${clientId}`);
  }
}
```

> [!TIP]- Ver respuesta
> **5 razones para cambiar**:
> 1. Cambios en la consulta **SQL** *Structured Query Language* o fuente de datos
> 2. Cambios en la lógica de cálculo de impuestos y totales
> 3. Cambios en el motor o plantilla de generación del PDF
> 4. Cambios en el canal o destinatario de notificación
> 5. Cambios en el formato o política de *logging*
>
> **Refactoring sugerido**: `BillableItemsRepository`, `TaxCalculator`, `InvoicePdfFormatter`, `InvoiceNotifier` (y mover el `logger` a un decorator transversal).

---

### 2.2 Open/Closed Principle (OCP)

<img src="assets/SOLID/02-solid-ocp-abierto-cerrado.webp" width="600" alt="Open/Closed Principle">

> *"Las entidades de software deben estar abiertas para extensión, pero cerradas para modificación."*

Consiste en poder agregar nuevos comportamientos **sin modificar el código existente**. El patrón Decorator es una forma clásica de lograrlo.

#### Violación del OCP

```typescript
class NotificationService {
  send(message: string, type: "email" | "sms" | "push"): void {
    if (type === "email") {
      this.emailClient.send(message);
    } else if (type === "sms") {
      this.smsClient.send(message);
    } else if (type === "push") {
      this.pushClient.send(message);
    }
    // Para agregar Slack, es necesario MODIFICAR esta clase
  }
}
```

#### Aplicando OCP

```typescript
// Abstracción
interface INotificationChannel {
  send(message: string): void;
}

// Implementaciones (cerradas para modificación)
class EmailChannel implements INotificationChannel {
  constructor(private client: EmailClient) {}
  send(message: string): void {
    this.client.send(message);
  }
}

class SmsChannel implements INotificationChannel {
  constructor(private client: SmsClient) {}
  send(message: string): void {
    this.client.send(message);
  }
}

// Agregar Slack NO modifica código existente
class SlackChannel implements INotificationChannel {
  constructor(private webhook: string) {}
  send(message: string): void {
    fetch(this.webhook, { method: "POST", body: JSON.stringify({ text: message }) });
  }
}

// Servicio abierto para extensión
class NotificationService {
  constructor(private channels: INotificationChannel[]) {}

  broadcast(message: string): void {
    this.channels.forEach(channel => channel.send(message));
  }
}
```

Un **Service** encapsula un comportamiento **reutilizable** del dominio o infraestructura (como enviar notificaciones por varios canales), mientras que un **Handler** orquesta **un flujo de negocio específico** apoyándose en servicios y repositorios.

#### Mini-ejercicio OCP

¿Cómo aplicarías OCP a este código?

```typescript
class DiscountCalculator {
  calculate(price: number, customerType: string): number {
    if (customerType === "regular") {
      return price * 0.95; // 5% off
    } else if (customerType === "premium") {
      return price * 0.85; // 15% off
    } else if (customerType === "vip") {
      return price * 0.75; // 25% off
    }
    return price;
  }
}
```

> [!TIP]- Ver respuesta
> ```typescript
> interface IDiscountStrategy {
>   calculate(price: number): number;
> }
>
> class RegularDiscount implements IDiscountStrategy {
>   calculate(price: number): number {
>     return price * 0.95;
>   }
> }
>
> class PremiumDiscount implements IDiscountStrategy {
>   calculate(price: number): number {
>     return price * 0.85;
>   }
> }
>
> class VipDiscount implements IDiscountStrategy {
>   calculate(price: number): number {
>     return price * 0.75;
>   }
> }
>
> // Agregar "StudentDiscount" no requiere modificar nada existente
> class StudentDiscount implements IDiscountStrategy {
>   calculate(price: number): number {
>     return price * 0.80; // 20% off
>   }
> }
>
> class DiscountCalculator {
>   constructor(private strategy: IDiscountStrategy) {}
>
>   calculate(price: number): number {
>     return this.strategy.calculate(price);
>   }
> }
> ```

---

### 2.3 Liskov Substitution Principle (LSP)

<img src="assets/SOLID/03-solid-lsp-sustitucion-liskov.webp" width="600" alt="Liskov Substitution Principle">

> *"Los objetos de una superclase deben poder ser reemplazados por objetos de sus subclases sin alterar la correctitud del programa."*

Si `B` implementa o hereda de `A`, cualquier consumidor que espere `A` debe poder trabajar con `B` sin sorpresas ni excepciones inesperadas. Los *Decorators* dependen por completo de este principio para ser intercambiables.

#### Violación del LSP

```typescript
class Rectangle {
  constructor(protected width: number, protected height: number) {}

  setWidth(w: number): void { this.width = w; }
  setHeight(h: number): void { this.height = h; }
  getArea(): number { return this.width * this.height; }
}

class Square extends Rectangle {
  setWidth(w: number): void {
    this.width = w;
    this.height = w; // Comportamiento inesperado
  }
  setHeight(h: number): void {
    this.height = h;
    this.width = h; // Comportamiento inesperado
  }
}

// Este código falla con Square
function testRectangle(rect: Rectangle): void {
  rect.setWidth(5);
  rect.setHeight(10);
  console.assert(rect.getArea() === 50); // Con Square da 100
}
```

#### Aplicando LSP

```typescript
interface IShape {
  getArea(): number;
}

class Rectangle implements IShape {
  constructor(private width: number, private height: number) {}
  getArea(): number { return this.width * this.height; }
}

class Square implements IShape {
  constructor(private side: number) {}
  getArea(): number { return this.side * this.side; }
}

// Ambas funcionan correctamente donde se espera IShape
function printArea(shape: IShape): void {
  console.log(`Area: ${shape.getArea()}`);
}
```

#### Mini-ejercicio LSP

¿Por qué este Decorator viola LSP?

```typescript
interface IRepository<T> {
  getById(id: string): T;
  save(entity: T): void;
}

class ReadOnlyRepositoryDecorator<T> implements IRepository<T> {
  constructor(private decoratee: IRepository<T>) {}

  getById(id: string): T {
    return this.decoratee.getById(id);
  }

  save(entity: T): void {
    throw new Error("This repository is read-only!");
  }
}
```

> [!TIP]- Ver respuesta
> **Viola LSP porque** el código que espera un `IRepository<T>` asume que puede invocar `save()`. Si sustituimos la implementación por `ReadOnlyRepositoryDecorator`, el programa **falla en tiempo de ejecución** donde antes funcionaba.
>
> **Solución**: Separar las interfaces (ISP ayuda aquí):
>
> ```typescript
> interface IReadRepository<T> {
>   getById(id: string): T;
> }
>
> interface IWriteRepository<T> {
>   save(entity: T): void;
> }
>
> interface IRepository<T> extends IReadRepository<T>, IWriteRepository<T> {}
>
> // Ahora ReadOnlyRepository solo implementa IReadRepository
> class ReadOnlyRepository<T> implements IReadRepository<T> {
>   constructor(private decoratee: IReadRepository<T>) {}
>
>   getById(id: string): T {
>     return this.decoratee.getById(id);
>   }
>   // No existe save() que pueda fallar
> }
> ```

---

### 2.4 Interface Segregation Principle (ISP)

<img src="assets/SOLID/04-solid-isp-segregacion-interfaces.webp" width="600" alt="Interface Segregation Principle">

> *"Ningún cliente debe ser forzado a depender de métodos que no usa."*

Es preferible definir interfaces **pequeñas y específicas** en lugar de interfaces grandes y monolíticas. Esto es **crucial para AOP**.

#### Violación del ISP

```typescript
interface IWorker {
  work(): void;
  eat(): void;
  sleep(): void;
}

class HumanWorker implements IWorker {
  work(): void { console.log("Trabajando..."); }
  eat(): void { console.log("Almorzando..."); }
  sleep(): void { console.log("Durmiendo..."); }
}

class RobotWorker implements IWorker {
  work(): void { console.log("Trabajando 24/7..."); }
  eat(): void { /* Los robots no comen */ }
  sleep(): void { /* Los robots no duermen */ }
}
```

#### Aplicando ISP

```typescript
interface IWorkable {
  work(): void;
}

interface IFeedable {
  eat(): void;
}

interface ISleepable {
  sleep(): void;
}

class HumanWorker implements IWorkable, IFeedable, ISleepable {
  work(): void { console.log("Trabajando..."); }
  eat(): void { console.log("Almorzando..."); }
  sleep(): void { console.log("Durmiendo..."); }
}

class RobotWorker implements IWorkable {
  work(): void { console.log("Trabajando 24/7..."); }
  // No necesita implementar eat() ni sleep()
}
```

#### Mini-ejercicio ISP

Refactoriza esta interfaz aplicando ISP:

```typescript
interface IUserService {
  createUser(data: UserData): User;
  deleteUser(id: string): void;
  getUserById(id: string): User;
  getAllUsers(): User[];
  updateUserEmail(id: string, email: string): void;
  updateUserPassword(id: string, password: string): void;
  sendPasswordResetEmail(email: string): void;
  verifyEmail(token: string): void;
  getUsersByRole(role: string): User[];
}
```

> [!TIP]- Ver respuesta
> ```typescript
> // CRUD básico
> interface IUserRepository {
>   create(data: UserData): User;
>   delete(id: string): void;
>   getById(id: string): User;
>   getAll(): User[];
> }
> // Consultas específicas
> interface IUserQueryService {
>   getByRole(role: string): User[];
> }
> // Actualización de perfil
> interface IUserProfileService {
>   updateEmail(id: string, email: string): void;
>   updatePassword(id: string, password: string): void;
> }
> // Autenticación
> interface IUserAuthService {
>   sendPasswordResetEmail(email: string): void;
>   verifyEmail(token: string): void;
> }
> ```
>
> El beneficio es que un componente que solo necesita leer usuarios depende únicamente de `IUserRepository.getById()`, sin acoplarse al resto de operaciones.

---

### 2.5 Dependency Inversion Principle (DIP)

<img src="assets/SOLID/05-solid-dip-inversion-dependencias.webp" width="600" alt="Dependency Inversion Principle">

> *"Los módulos de alto nivel no deben depender de módulos de bajo nivel. Ambos deben depender de abstracciones."*

Las dependencias deben apuntar hacia abstracciones, no hacia implementaciones concretas. **El consumidor define la forma de la abstracción**.

#### Violación del DIP

```typescript
// Alto nivel depende de bajo nivel
class OrderProcessor {
  private emailSender = new SmtpEmailSender();          // Dependencia concreta
  private repository = new MySqlOrderRepository();      // Dependencia concreta

  process(order: Order): void {
    this.repository.save(order);
    this.emailSender.send(order.customerEmail, "Order confirmed");
  }
}
```

#### Aplicando DIP

```typescript
// Abstracciones definidas por el consumidor (alto nivel)
interface IOrderRepository {
  save(order: Order): void;
}

interface INotificationSender {
  send(to: string, message: string): void;
}

// Alto nivel depende de abstracciones
class OrderProcessor {
  constructor(
    private repository: IOrderRepository,         // Abstracción
    private notificationSender: INotificationSender // Abstracción
  ) {}

  process(order: Order): void {
    this.repository.save(order);
    this.notificationSender.send(order.customerEmail, "Order confirmed");
  }
}

// Bajo nivel implementa las abstracciones
class MySqlOrderRepository implements IOrderRepository {
  save(order: Order): void {
    // Implementación específica de MySQL
  }
}

class SmtpEmailSender implements INotificationSender {
  send(to: string, message: string): void {
    // Implementación específica de SMTP
  }
}

// Composición en el Composition Root
const processor = new OrderProcessor(
  new MySqlOrderRepository(),
  new SmtpEmailSender()
);
```

#### Cómo colaboran DIP y la Inyección por Constructor

El principio **DIP** establece la regla arquitectónica (*depender de abstracciones*), mientras que la **DI** *Dependency Injection* mediante **Inyección por Constructor** (*Constructor Injection*) es el mecanismo práctico que lo hace posible:

- **DIP** define las interfaces (`IOrderRepository`, `INotificationSender`) en función de lo que necesita `OrderProcessor`, sin mencionar MySQL ni SMTP.
- **Inyección por Constructor** evita que `OrderProcessor` haga `new` de sus dependencias; en su lugar las recibe ya construidas desde fuera (en el *Composition Root* o desde un test).
- Gracias a esa combinación, puedes intercambiar implementaciones reales, *mocks* de prueba o **Decorators** sin tocar una sola línea de `OrderProcessor`.

#### Mini-ejercicio DIP

¿Qué problema tiene este código y cómo lo arreglarías?

```typescript
class PaymentService {
  processPayment(amount: number, cardNumber: string): boolean {
    const stripeClient = new StripeClient("sk_live_xxx");
    return stripeClient.charge(amount, cardNumber);
  }
}
```

> [!TIP]- Ver respuesta
> **Problemas**:
> 1. `PaymentService` depende directamente de `StripeClient` (concreto)
> 2. No es posible cambiar a PayPal sin modificar `PaymentService`
> 3. No es posible hacer pruebas unitarias sin realizar cargos reales en Stripe
>
> **Solución**:
>
> ```typescript
> interface IPaymentGateway {
>   charge(amount: number, cardNumber: string): boolean;
> }
>
> class StripeGateway implements IPaymentGateway {
>   constructor(private apiKey: string) {}
>
>   charge(amount: number, cardNumber: string): boolean {
>     const client = new StripeClient(this.apiKey);
>     return client.charge(amount, cardNumber);
>   }
> }
>
> class PayPalGateway implements IPaymentGateway {
>   charge(amount: number, cardNumber: string): boolean {
>     // Implementación de PayPal
>     return true;
>   }
> }
>
> class PaymentService {
>   constructor(private gateway: IPaymentGateway) {} // Abstracción
>   processPayment(amount: number, cardNumber: string): boolean {
>     return this.gateway.charge(amount, cardNumber);
>   }
> }
>
> // Fácil de cambiar y testear
> const service = new PaymentService(new StripeGateway("sk_live_xxx"));
> // const service = new PaymentService(new PayPalGateway());
> // const service = new PaymentService(new MockPaymentGateway());
> ```

---

## 3. Composición sobre Herencia y el Patrón Decorator

Para construir AOP mediante diseño SOLID necesitamos una pieza más: el principio de **favorecer la composición sobre la herencia**, materializado en el [Patrón Decorator](Patrones/Decorator.md).

### Relación "ES-UN" vs. "TIENE-UN"

- **Herencia ("ES-UN"):** `AuditingOrderService extends OrderService`. Crea jerarquías rígidas en tiempo de compilación. Si quieres combinar 3 aspectos (*Seguridad*, *Auditoría*, *Transacciones*) en distintas combinaciones, terminas con una explosión combinatoria de subclases (`AuditedTransactionalOrderService`, `SecuredAuditedOrderService`, etc.). Además, un cambio en la clase base puede romper subclases inesperadamente (*fragile base class*).
- **Composición ("TIENE-UN"):** `AuditingDecorator` **tiene una** referencia a cualquier objeto que implemente la misma interfaz (`private decoratee: ICommandService<T>`). Puedes apilar y reordenar responsabilidades dinámicamente en tiempo de ejecución sin tocar el código de negocio.

<img src="assets/Patrones/decorator-capas.gif" width="900" alt="Patrón Decorator: capas envolventes con el mismo contrato execute()">

Como el decorador y el servicio base comparten exactamente la misma interfaz, para el consumidor son indistinguibles (**LSP**) y cada nuevo aspecto se agrega sin modificar lo existente (**OCP**).

---

## 4. Refactoring Progresivo: De Violaciones SOLID a AOP

Partamos de una situación inicial realista y refactoricemos paso a paso hasta obtener un diseño preparado para AOP.

<img src="assets/Unidad%20VIII%20-%20Programacion%20orientada%20a%20aspectos/refactoring-aop.gif" width="900" alt="Transformación progresiva desde IProductService monolítica hacia CQS, Parameter Objects y una única interfaz genérica ICommandService, reduciendo M por N decoradores a M más N clases.">

### Situación Inicial: `IProductService` (Violación de ISP, SRP, OCP)

```typescript
// PROBLEMA: Interfaz muy amplia
interface IProductService {
  getFeaturedProducts(): Product[];
  deleteProduct(id: string): void;
  getProductById(id: string): Product;
  insertProduct(product: Product): void;
  updateProduct(product: Product): void;
  searchProducts(criteria: SearchCriteria): Product[];
  updateProductReviewTotals(id: string, reviews: Review[]): void;
  adjustInventory(id: string, decrease: boolean, quantity: number): void;
  updateHasTierPricesProperty(product: Product): void;
  updateHasDiscountsApplied(id: string, description: string): void;
}
```

**Problemas**:
- **ISP**: Ningún consumidor utiliza todos los métodos al mismo tiempo
- **SRP**: Múltiples razones para cambiar (inventario, precios, reseñas, descuentos, etc.)
- **OCP**: Cada nueva operación obliga a modificar la interfaz y todas sus implementaciones

---

### 4.1 Separar Reads de Writes (CQS)

El principio **CQS** (*Command-Query Separation*) establece que una operación debe ser una consulta (**Query**) **o** un comando (**Command**), nunca ambas:

- **Commands**: Operaciones que modifican estado (crean, actualizan o eliminan). No retornan datos de consulta (suelen retornar `void`, o un identificador/estado si es indispensable).
- **Queries**: Operaciones que solo leen estado. No producen efectos secundarios observables y retornan datos.

En AOP esto es fundamental porque los **Commands** suelen requerir transacciones, auditoría y autorización estricta, mientras que los **Queries** requieren caché u optimización de lectura y **no** necesitan abrir transacciones de escritura.

```typescript
// Queries: solo leen, no modifican estado
interface IProductQueryService {
  getFeaturedProducts(): Product[];
  getProductById(id: string): Product;
  searchProducts(criteria: SearchCriteria): Product[];
}

// Commands: modifican estado
interface IProductCommandService {
  deleteProduct(id: string): void;
  insertProduct(product: Product): void;
  updateProduct(product: Product): void;
  updateProductReviewTotals(id: string, reviews: Review[]): void;
  adjustInventory(id: string, decrease: boolean, quantity: number): void;
}
```

**Beneficios**:
- Transacciones aplicadas solo a *commands*
- Caché aplicada solo a *queries*
- Interfaces más pequeñas y cohesivas

---

### 4.2 Segregar Interfaces (ISP)

```typescript
// Una interfaz por operación
interface IAdjustInventoryService {
  adjustInventory(productId: string, decrease: boolean, quantity: number): void;
}
interface IUpdateProductReviewTotalsService {
  updateProductReviewTotals(productId: string, reviews: Review[]): void;
}
interface IDeleteProductService {
  deleteProduct(productId: string): void;
}
// ... una por cada operación
```

**Ventaja**: Cada clase tiene una **única responsabilidad** (SRP).

**¿Siempre conviene segregar al máximo?** Este ejemplo muestra el caso **extremo** para ilustrar el camino hacia AOP. En la práctica, agrupa operaciones **cohesivas** que siempre se usen juntas, compartan los mismos requisitos transversales y cambien por las mismas razones:

```typescript
// Agrupación razonable por cohesión
interface IProductRepository {
  getById(id: string): Product;
  getAll(): Product[];
  save(product: Product): void;
  delete(id: string): void;
}
// Separado porque tiene lógica y requisitos propios
interface IAdjustInventory {
  execute(command: AdjustInventory): void;
}
// Separado porque es una query compleja con caché
interface ISearchProducts {
  execute(query: SearchCriteria): Product[];
}
```

---

### 4.3 Extraer Parameter Objects

Un **Parameter Object** es un objeto que encapsula un conjunto de parámetros relacionados en lugar de pasarlos como argumentos sueltos. Estos objetos permiten definir firmas uniformes mediante genéricos, habilitan decoradores reutilizables y permiten validar invariantes desde el constructor.

```typescript
// Sin Parameter Objects: firmas inconsistentes
interface IOrderService {
  createOrder(customerId: string, items: OrderItem[]): void;
  cancelOrder(orderId: string, reason: string): void;
  shipOrder(orderId: string, trackingNumber: string, carrier: string): void;
}
```

```typescript
// Con Parameter Objects: firmas consistentes
interface ICommandService<TCommand extends object> {
  execute(command: TCommand): void; // Siempre igual
}

class CreateOrderHandler implements ICommandService<CreateOrder> {
  execute(command: CreateOrder): void { /* ... */ }
}
class CancelOrderHandler implements ICommandService<CancelOrder> {
  execute(command: CancelOrder): void { /* ... */ }
}
class ShipOrderHandler implements ICommandService<ShipOrder> {
  execute(command: ShipOrder): void { /* ... */ }
}
```

Un Parameter Object bien diseñado tiene la siguiente estructura:

```typescript
class CreateOrder {
  readonly customerId: string;
  readonly items: readonly OrderItem[];

  // Constructor con validación de invariantes
  constructor(customerId: string, items: OrderItem[]) {
    if (!customerId) throw new Error("Customer ID is required");
    if (!items || items.length === 0) throw new Error("At least one item required");

    this.customerId = customerId;
    this.items = Object.freeze([...items]); // Inmutabilidad
  }

  getTotalItems(): number {
    return this.items.length;
  }

  equals(other: CreateOrder): boolean {
    return this.customerId === other.customerId &&
           this.items.length === other.items.length;
  }
}
```

Aplicándolo a nuestro ejercicio de productos, también protegemos los invariantes en el constructor (por ejemplo, evitar listas vacías que provocarían una división por cero al calcular el promedio de reseñas):

```typescript
class AdjustInventory {
  readonly productId: string;
  readonly decrease: boolean;
  readonly quantity: number;

  constructor(productId: string, decrease: boolean, quantity: number) {
    if (!productId) throw new Error("Product ID is required");
    if (quantity <= 0) throw new Error("Quantity must be greater than zero");

    this.productId = productId;
    this.decrease = decrease;
    this.quantity = quantity;
  }
}

class UpdateProductReviewTotals {
  readonly productId: string;
  readonly reviews: readonly Review[];

  constructor(productId: string, reviews: Review[]) {
    if (!productId) throw new Error("Product ID is required");
    if (!reviews || reviews.length === 0) {
      throw new Error("At least one review is required");
    }

    this.productId = productId;
    this.reviews = Object.freeze([...reviews]);
  }
}
```

**Patrón emergente**:
- Todas las operaciones tienen un método `execute()`
- Todas reciben un único parámetro (el comando o la consulta)
- Todas comparten exactamente la misma forma contractual

---

### 4.4 Unificar con una Abstracción Común

Al ver que todas las operaciones comparten la forma `execute(comando)`, la tentación inicial es crear una interfaz **no genérica**:

```typescript
// Primer intento (sin genéricos): rompe LSP
interface ICommandServiceRaw {
  execute(command: object): void;
}

class AdjustInventoryRaw implements ICommandServiceRaw {
  execute(cmd: object): void {
    const command = cmd as AdjustInventory; // Cast peligroso en runtime
    // ...
  }
}
```

El problema es que **viola LSP**: el compilador permite inyectar `UpdateProductReviewTotalsService` en un controlador que envía `AdjustInventory`, y el fallo solo explota en tiempo de ejecución.

La solución elegante es usar **genéricos** para restaurar LSP en tiempo de compilación:

```typescript
// Contrato único para Commands (escritura)
interface ICommandService<TCommand extends object> {
  execute(command: TCommand): void;
}

// Contrato único para Queries (lectura)
interface IQueryService<TQuery extends object, TResult> {
  execute(query: TQuery): TResult;
}
```

<img src="assets/Unidad%20VIII%20-%20Programacion%20orientada%20a%20aspectos/lsp-genericos-aop.gif" width="900" alt="Comparación entre ICommandService sin genéricos, que compila pero falla en tiempo de ejecución violando LSP, e ICommandService con genéricos, donde TypeScript bloquea el error al compilar.">

> [!NOTE] "¿Y no terminamos con demasiadas clases?"
> Es normal sentir incomodidad al pasar de una clase grande a varios comandos y handlers. Sin embargo, **el número de clases es una mala métrica de mantenibilidad**: el código ejecutable es exactamente el mismo, pero ahora cada caso de uso tiene su lugar. En lugar de agrupar operaciones dentro de una clase gigante, las agrupas por carpeta o módulo (por ejemplo, `services/products/`).

> [!NOTE] Variante con resultado en Commands
> En algunos sistemas un comando necesita devolver un valor (por ejemplo, el `Order` recién creado o su `id` generado). En esos casos suele utilizarse una interfaz como `ICommandHandler<TCommand, TResult>` con `execute(command: TCommand): TResult`, manteniendo exactamente el mismo mecanismo de composición y decoración.

Implementaciones concretas para el módulo de productos:

```typescript
class AdjustInventoryService implements ICommandService<AdjustInventory> {
  constructor(private repository: IInventoryRepository) {}

  execute(command: AdjustInventory): void {
    const { productId, decrease, quantity } = command;

    if (decrease) {
      this.repository.decreaseStock(productId, quantity);
    } else {
      this.repository.increaseStock(productId, quantity);
    }
  }
}

class UpdateProductReviewTotalsService
  implements ICommandService<UpdateProductReviewTotals> {

  constructor(private repository: IProductRepository) {}

  execute(command: UpdateProductReviewTotals): void {
    const { productId, reviews } = command;
    // Seguro: el constructor de UpdateProductReviewTotals garantiza reviews.length > 0
    const avgRating = reviews.reduce((sum, r) => sum + r.rating, 0) / reviews.length;

    this.repository.updateRating(productId, avgRating);
  }
}

// Ejemplo de Query unificado
class SearchProducts {
  constructor(readonly term: string, readonly maxResults: number = 20) {}
}

class SearchProductsService implements IQueryService<SearchProducts, Product[]> {
  constructor(private repository: IProductRepository) {}

  execute(query: SearchProducts): Product[] {
    return this.repository.search(query.term, query.maxResults);
  }
}
```

> [!TIP] Conexión con Programación Asíncrona
> En aplicaciones reales con bases de datos o APIs externas (como viste en [Unidad VI - Programación asíncrona](Unidad%20VI%20-%20Programacion%20as%C3%ADncrona.md)), `execute()` devuelve `Promise<void>` o `Promise<TResult>`. El diseño es idéntico: basta con declarar `async execute(...)` y usar `await this.decoratee.execute(...)` dentro de cada Decorator.

---

## 5. Aplicando Cross-Cutting Concerns con Decorators

### ¿Por qué aquí y no en el Repository?

Podrías pensar en decorar los repositorios (`IProductRepository`), pero ese nivel es demasiado granular:

- **Atomicidad de negocio:** un caso de uso suele llamar a varios repositorios. Si abres transacciones por repositorio, una misma operación de negocio podría quedar partida en múltiples transacciones.
- **Intención completa:** al auditar o autorizar un *command* (`AdjustInventory`) conservas el **por qué** ocurrió el cambio, no solo qué fila de tabla se modificó.
- **Modelo de paso de mensajes (*message-passing*):** al encapsular cada operación en un objeto de datos, dejas atrás las llamadas sueltas tipo **RPC** (*Remote Procedure Call*) y obtienes comandos serializables a **JSON** (*JavaScript Object Notation*), fáciles de auditar, encolar o reproducir (*replay*).

Ahora que **todas las operaciones comparten la misma interfaz genérica**, basta con escribir **un único Decorator por cada aspecto transversal** y funcionará con cualquier comando o consulta del sistema.

> [!IMPORTANT] Clases reales en TypeScript
> Observa la restricción `TCommand extends object`. Como `AuditingCommandDecorator` y `SecurityCommandDecorator` leen `command.constructor.name` para identificar la operación, los Parameter Objects deben instanciarse como **clases** (`new AdjustInventory(...)`). En un sistema de tipos estructural como TypeScript, un objeto literal (`{ productId: "1", ... }`) cumpliría la forma del tipo, pero su `constructor.name` sería `"Object"`.

### Ejemplo: Transaction Decorator

```typescript
class TransactionCommandDecorator<TCommand extends object>
  implements ICommandService<TCommand> {

  constructor(
    private decoratee: ICommandService<TCommand>,
    private transactionManager: ITransactionManager
  ) {}

  execute(command: TCommand): void {
    this.transactionManager.begin();

    try {
      this.decoratee.execute(command); // delega al servicio real
      this.transactionManager.commit();
    } catch (error) {
      this.transactionManager.rollback();
      throw error;
    }
  }
}
```

### Ejemplo: Auditing Decorator

El registro de auditoría debe ejecutarse **al volver** de la operación mediante `try / catch`. Si registráramos antes de delegar y el comando fallara con un *rollback*, quedaría un registro falso indicando que la acción ocurrió cuando en realidad fue revertida:

```typescript
class AuditingCommandDecorator<TCommand extends object>
  implements ICommandService<TCommand> {

  constructor(
    private decoratee: ICommandService<TCommand>,
    private auditLogger: IAuditLogger,
    private userContext: IUserContext
  ) {}

  execute(command: TCommand): void {
    const user = this.userContext.getCurrentUser();
    const commandName = command.constructor.name;

    try {
      this.decoratee.execute(command);
      this.auditLogger.log({
        status: "SUCCESS",
        user: user.id,
        action: commandName,
        timestamp: new Date(),
        data: command
      });
    } catch (error) {
      this.auditLogger.log({
        status: "FAILED",
        user: user.id,
        action: commandName,
        timestamp: new Date(),
        error: error instanceof Error ? error.message : String(error)
      });
      throw error;
    }
  }
}
```

### Ejemplo: Security Decorator

```typescript
class SecurityCommandDecorator<TCommand extends object>
  implements ICommandService<TCommand> {

  constructor(
    private decoratee: ICommandService<TCommand>,
    private authService: IAuthorizationService,
    private userContext: IUserContext
  ) {}

  execute(command: TCommand): void {
    const user = this.userContext.getCurrentUser();
    const commandName = command.constructor.name;

    if (!this.authService.canExecute(user, commandName)) {
      throw new UnauthorizedError(`User ${user.id} cannot execute ${commandName}`);
    }

    this.decoratee.execute(command);
  }
}
```

Dos buenas prácticas clave en seguridad con este patrón:
- **Metadatos pasivos:** cada comando puede declarar el rol o permiso requerido como dato puro, sin acoplar lógica ni *frameworks* web al dominio.
- **Seguridad por defecto (*fail-closed*):** si un comando no tiene permisos configurados, `canExecute` debe rechazarlo con error, nunca asumir que "todos pueden ejecutarlo".

### Ejemplo para Queries: Caching Decorator

Para cerrar el lado de lectura de **CQS**, un único `CachingQueryDecorator` puede cachear cualquier consulta que implemente `IQueryService<TQuery, TResult>`:

```typescript
class CachingQueryDecorator<TQuery extends object, TResult>
  implements IQueryService<TQuery, TResult> {

  private cache = new Map<string, TResult>();

  constructor(private decoratee: IQueryService<TQuery, TResult>) {}

  execute(query: TQuery): TResult {
    const key = `${query.constructor.name}:${JSON.stringify(query)}`;

    if (this.cache.has(key)) {
      return this.cache.get(key)!;
    }

    const result = this.decoratee.execute(query);
    this.cache.set(key, result);
    return result;
  }
}
```

---

## 6. Composición de Decorators y Orden de Capas

Toda la conexión entre handlers concretos y aspectos transversales ocurre en un único lugar: el **Composition Root** (el punto de entrada donde se ensamblan las dependencias de la aplicación).

```typescript
// Composición manual (Composition Root)
const repository = new SqlInventoryRepository(connectionString);
const service = new AdjustInventoryService(repository);

// 1. Envolvemos el núcleo con transacciones
const withTransaction = new TransactionCommandDecorator(
  service,
  transactionManager
);

// 2. Agregamos auditoría alrededor de la transacción
const withAudit = new AuditingCommandDecorator(
  withTransaction,
  auditLogger,
  userContext
);

// 3. Finalmente seguridad en la capa más externa
const fullyDecorated = new SecurityCommandDecorator(
  withAudit,
  authService,
  userContext
);

// El controlador recibe el servicio completamente decorado
// y él ni siquiera sabe que hay decorators aplicados
const controller = new InventoryController(fullyDecorated);
```

Para no repetir esta cadena en cada controlador y mantener DRY el *Composition Root*, conviene extraer una función auxiliar genérica:

```typescript
function decorate<T extends object>(service: ICommandService<T>): ICommandService<T> {
  const withTx = new TransactionCommandDecorator(service, transactionManager);
  const withAudit = new AuditingCommandDecorator(withTx, auditLogger, userContext);
  return new SecurityCommandDecorator(withAudit, authService, userContext);
}

const controller = new InventoryController(decorate(new AdjustInventoryService(repository)));
```

<img src="assets/Unidad%20VIII%20-%20Programacion%20orientada%20a%20aspectos/aop-capas.gif" width="900" alt="Flujo de ejecución entre capas de Decorators en ICommandService: caso exitoso con commit y caso de error con rollback">

### ¿Importa el orden de los Decorators?

**Sí, y mucho.** El orden en que envuelves los decoradores define el orden de ejecución tanto a la entrada como a la salida:

- **`Security` debe ir por fuera:** Si colocas `Transaction` por fuera de `Security`, cada petición no autorizada abriría y cerraría una transacción en la base de datos innecesariamente antes de ser rechazada.
- **¿`Auditing` va dentro o fuera de `Transaction`? Depende de dónde guardes el registro:**
	- **En la misma base de datos (`AuditTrail` transaccional):** `Auditing` va **dentro** de `Transaction` (`Security → Transaction → Auditing → Handler`), para que si hay *rollback*, la entrada de auditoría también se revierta atómicamente.
	- **En un sistema externo (logs, consola, Sentry):** `Auditing` va **fuera** de `Transaction` (`Security → Auditing → Transaction → Handler`), para capturar el resultado definitivo tras el `commit` o registrar el fallo después del `rollback`.
- **`Retry` (si existiera) debe ir por fuera de `Transaction`:** Para reintentar una transacción completa desde cero tras un fallo transitorio, no dentro de una transacción ya abortada.

---

## 7. Casos de Uso Reales en la Industria

Aunque en clase construimos los decoradores manualmente para entender el mecanismo, la misma idea impulsa gran parte de la infraestructura moderna de desarrollo web y *backend*:

| Escenario real | Herramientas o frameworks habituales | Qué problema transversal resuelve |
| --- | --- | --- |
| **Middlewares e interceptores en APIs web** | Express, Fastify, NestJS, Next.js | Autenticación **JWT** *JSON Web Token*, **CORS** *Cross-Origin Resource Sharing*, *rate limiting*, compresión y manejo centralizado de errores **HTTP** *Hypertext Transfer Protocol* |
| **Interceptores en clientes HTTP** | Axios, Angular `HttpInterceptor`, *wrappers* de `fetch` | Inyección automática de la cabecera `Authorization`, renovación de *tokens* vencidos (*refresh token*) y reintentos con espera progresiva (*exponential backoff*) |
| **Transacciones y seguridad declarativa** | Spring Boot (`@Transactional`, `@PreAuthorize`, `@Cacheable`), NestJS (`@UseGuards`, `@UseInterceptors`), .NET MediatR (`IPipelineBehavior`) | Envolver casos de uso o **APIs** *Application Programming Interface* con transacciones, permisos por rol y caché sin tocar la lógica de negocio |
| **Observabilidad y telemetría** | OpenTelemetry, Datadog, Sentry | Trazabilidad distribuida (*distributed tracing*), medición de latencia por operación y captura centralizada de excepciones |
| **Resiliencia en sistemas distribuidos** | Cockatiel, Polly, Resilience4j | Políticas de *Retry*, *Timeout*, *Circuit Breaker* y *Bulkhead* alrededor de llamadas a servicios externos o pasarelas de pago |
| **Auditoría y cumplimiento regulatorio** | Banca, *FinTech*, sistemas de salud | Registro inmutable (*audit trail*) de quién ejecutó cada operación sensible, cuándo ocurrió y si se confirmó o falló |

### Ejemplo reconocible: Middleware HTTP como Decorator

Un *middleware* en Express o Fastify sigue exactamente el mismo patrón de envolver una operación (`antes → next() → después`):

```typescript
// Misma estructura que nuestros Decorators, aplicada a peticiones HTTP
function timingMiddleware(req: Request, res: Response, next: () => void): void {
  const start = Date.now();

  res.on("finish", () => {
    const duration = Date.now() - start;
    console.log(`${req.method} ${req.url} -> ${res.statusCode} (${duration}ms)`);
  });

  next(); // Delega al siguiente middleware o al controlador
}
```

### ¿Cuándo SÍ y cuándo NO usar AOP?

- **Úsalo** cuando una preocupación sea técnica o de soporte, se repita en múltiples comandos/consultas y pueda expresarse de forma uniforme sin conocer los detalles internos de cada caso de uso (autorización, *logging*, transacciones, caché, métricas, reintentos).
- **No lo uses** para ocultar reglas de negocio específicas de un único caso de uso (por ejemplo, calcular descuentos VIP o decidir cuándo enviar un correo de bienvenida según el tipo de pedido). Si necesitas `if (command instanceof ...)` dentro de un decorator genérico, esa lógica pertenece a un handler, a un evento de dominio o a un decorator específico de ese comando.

---

## 8. Ventajas, Contexto y Cierre

### Ventajas del Enfoque AOP por Diseño

- **Sin herramientas especiales ni "magia":** No dependes de bibliotecas de *weaving* ni *proxies* dinámicos; todo se verifica en tiempo de compilación con TypeScript.
- **Mantenibilidad (OCP y SRP):** Agregar una nueva operación solo requiere crear su Parameter Object y su Handler; agregar un nuevo aspecto solo requiere crear un Decorator. Si tienes 10 aspectos y 20 comandos, necesitas **10 + 20 = 30 clases**, en lugar de duplicar 10 aspectos en 20 métodos.
- **Testabilidad aislada:** Puedes probar la lógica de negocio sin aspectos y cada aspecto por separado sin lógica de negocio:

```typescript
describe("AdjustInventoryService", () => {
  it("should decrease stock without needing transactions or auth", () => {
    const mockRepo = new MockInventoryRepository();
    const handler = new AdjustInventoryService(mockRepo);

    handler.execute(new AdjustInventory("prod-1", true, 5));

    expect(mockRepo.lastDecreased).toEqual({ id: "prod-1", qty: 5 });
  });
});

describe("AuditingCommandDecorator", () => {
  it("should log FAILED when the inner service throws", () => {
    const failingService: ICommandService<AdjustInventory> = {
      execute() { throw new Error("Insufficient stock"); }
    };
    const mockAudit = new MockAuditLogger();
    const decorator = new AuditingCommandDecorator(
      failingService,
      mockAudit,
      new FakeUserContext("user-42")
    );

    expect(() => decorator.execute(new AdjustInventory("prod-1", true, 99))).toThrow();
    expect(mockAudit.entries[0].status).toBe("FAILED");
  });
});
```

### Cómo encaja AOP con DDD y TDD

A lo largo de tu carrera verás que AOP por diseño suele convivir con otros dos enfoques arquitectónicos:

| Enfoque | Pregunta que responde | Cómo colabora con esta unidad |
| --- | --- | --- |
| **DDD** (*Domain-Driven Design*) | ¿Qué conceptos y reglas del negocio modelamos? | Mantiene el dominio limpio de infraestructura (bases de datos, logs, seguridad) |
| **TDD** (*Test-Driven Development*) | ¿Cómo verificamos que funciona antes de cambiarlo? | Las interfaces pequeñas y los *Parameter Objects* facilitan tests rápidos y aislados |
| **AOP** (*Aspect-Oriented Programming*) | ¿Cómo aplicamos preocupaciones transversales sin duplicación? | Encapsula infraestructura en *Decorators* componibles |

### El Flujo Completo

```
1. Identificar violaciones SOLID y código transversal duplicado
              ↓
2. Separar operaciones con CQS (Commands vs. Queries)
              ↓
3. Extraer Parameter Objects con invariantes validados
              ↓
4. Unificar detrás de interfaces genéricas (ICommandService / IQueryService)
              ↓
5. Crear un Decorator por cada Cross-Cutting Concern
              ↓
6. Componer las capas en el Composition Root respetando el orden
```

### Preguntas de Reflexión

1. ¿Por qué es imprescindible que todo Decorator cumpla estrictamente con **LSP**?
2. Si tienes 10 aspectos transversales y 20 comandos, ¿cuántas clases necesitas con este enfoque frente a implementar cada aspecto dentro de cada método?
3. ¿Qué aspectos serían candidatos para aplicar **solo a queries** y cuáles **solo a commands**?
4. ¿Qué ocurre si inviertes el orden entre `SecurityCommandDecorator` y `TransactionCommandDecorator`?
5. ¿En qué casos concretos podría justificarse usar herramientas automáticas de *weaving* en lugar de composición manual?

> [!TIP] SOLID son guías, no dogmas
> Lograr que un sistema esté 100% cerrado a modificaciones no es posible ni deseable. Si trabajas en un proyecto *legacy* donde refactorizar hacia interfaces genéricas implica demasiado riesgo, recurrir temporalmente a herramientas de *weaving* o *proxies* puede ser una decisión pragmática válida.

---

### Parte Práctica

**Práctica:** [Sistema de Pedidos (AOP)](https://github.com/italovisconti/Guias-Practicas-Topicos/blob/main/AOP/Sistema_de_Pedidos.md)
