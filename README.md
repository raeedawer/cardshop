# Cardshop

Cardshop is a Java 17 and Spring Boot web application for products offered by multiple providers. Customers can search for products, compare provider prices, build a shopping cart, and create separate purchase orders for each provider.

The application renders HTML with Spring MVC and Thymeleaf, uses Spring Security for form-based authentication, and stores its data in MySQL through Spring Data JPA.

## Features

- **Customer accounts:** registration with contact details and a shipping address, BCrypt password hashing, login, and logout.
- **Product search:** substring matching against product names and product codes.
- **Product details:** product descriptions, categories, images, and available providers.
- **Provider offers:** provider information, unit prices, shipping-policy ranges, and the lowest available offer price.
- **Shopping cart:** persisted line items containing the selected product, provider, quantity, unit price, and line total.
- **Purchase orders:** cart items grouped into a separate order for each provider.
- **Order history:** orders associated with the signed-in customer.
- **Viewed products:** records of products visited by each customer.

The implementation notes below describe unfinished behavior that affects some of these workflows.

## Technology stack

| Area | Technology |
| --- | --- |
| Language | Java 17 |
| Application framework | Spring Boot 3.1.2 |
| Web | Spring MVC |
| Templates | Thymeleaf with Spring Security integration |
| Authentication | Spring Security, JDBC user lookup, BCrypt |
| Persistence | Spring Data JPA, Hibernate, Jakarta Persistence |
| Database | MySQL |
| Build | Maven Wrapper, configured for Maven 3.9.4 |
| Boilerplate | Lombok |
| Test dependencies | Spring Boot Test and Spring Security Test |

Dependencies are defined in [pom.xml](pom.xml). The repository does not specify a MySQL server version.

## Architecture

Cardshop runs as a single Spring Boot application. Controllers handle form submissions and prepare view data, services implement application behavior, and repositories handle persistence.

~~~mermaid
flowchart TD
    Browser["Browser"]
    Security["Spring Security"]
    Auth["JDBC user lookup and BCrypt"]
    Controllers["MVC controllers"]
    Services["Application services"]
    Repositories["JPA repositories and Hibernate"]
    Views["Thymeleaf templates"]
    Database[("MySQL")]

    Browser -->|"HTTP requests"| Security
    Security -->|"Allowed requests"| Controllers
    Security -->|"Authentication"| Auth
    Auth --> Database
    Controllers --> Services
    Services --> Repositories
    Repositories --> Database
    Controllers -->|"Model attributes"| Views
    Views -->|"HTML"| Browser
~~~

Authentication reads customer credentials and authorities through `JdbcUserDetailsManager`. Product, cart, order, and browsing-history operations use JPA repositories.

Search results, product details, the cart, and order history are rendered as conditional sections of `home.html`. The controllers select the content by supplying different model attributes.

### Main data models

| Model | Responsibility |
| --- | --- |
| `Client` | Customer details, password hash, account state, shipping address, and roles |
| `Role` | Account authorities |
| `Product` | Product code, name, description, category, image, and provider associations |
| `Provider` | Provider details, rating value, and shipping-policy association |
| `ProductProviders` | A product/provider association with its unit price |
| `CardItem` | A customer's product selection, provider, quantity, prices, and optional order association |
| `PurchaseOrder` | Provider-specific order, customer, line items, address, and totals |
| `ShippingPolicy` | Shipping ranges, price, and free-shipping threshold |
| `VisitedItems` | Customer/product visit records |

### How order creation works

1. Load the current customer's cart items that are not associated with an order.
2. Group the items by provider.
3. Create a `PurchaseOrder` for each provider.
4. Calculate each order's total from its line-item totals.
5. Copy the customer's shipping address and associate the items with the order.
6. Save the orders within a transaction.

Items assigned to an order are excluded from subsequent active-cart queries. Unit prices are retrieved on the server when items are added to the cart.

The order-creation logic is in [PurchaseOrderService](src/main/java/com/oenastech/service/PurchaseOrderService.java).

## Project structure

Java packages are under `src/main/java/com/oenastech/`.

| Path | Contents |
| --- | --- |
| `CartShopApplication.java` | Application entry point |
| `controller/` | MVC request handlers |
| `service/` | Application logic |
| `repositary/` | Spring Data JPA repositories |
| `model/` | Persistence entities |
| `dto/` | Form and data objects |
| `securityconfig/` | Authentication and authorization configuration |
| `src/main/resources/templates/` | Login, registration, storefront, and access-denied templates |
| `src/main/resources/static/` | Stylesheets and images |
| `src/main/resources/application.properties` | Database and logging settings |
| `src/test/java/com/oenastech/` | Application tests |

The spelling `repositary` and class name `CardItem` reflect the existing source. Build the application from the root `pom.xml`; the tracked `bin/` directory contains compiled classes and copied resources.

## Local setup

### Prerequisites

- JDK 17, with `JAVA_HOME` pointing to the JDK installation.
- Git.
- A running MySQL server.
- An application database account and a compatible schema with initial data.
- Access to Maven Central for the Maven Wrapper and dependencies.

**Database setup:** The application currently expects a pre-existing schema. Migration scripts and sample-data scripts are not included. An empty database alone is insufficient: roles, products, providers, prices, and their relationships must be initialized separately. See [Implementation notes](#implementation-notes) for the current role and home-page limitations.

### 1. Clone the repository

~~~bash
git clone https://github.com/raeedawer/cardshop.git
cd cardshop
~~~

Check the Java and Maven versions:

~~~bash
java -version
sh ./mvnw --version
~~~

On Windows, use `.\mvnw.cmd --version`.

### 2. Configure MySQL

The default database URL is `jdbc:mysql://localhost:3306/testshop`. Override the connection settings with environment variables for your local database account.

Linux/macOS:

~~~bash
export SPRING_DATASOURCE_URL='jdbc:mysql://localhost:3306/testshop'
export SPRING_DATASOURCE_USERNAME='your_database_user'
export SPRING_DATASOURCE_PASSWORD='your_database_password'
~~~

Windows PowerShell:

~~~powershell
$env:SPRING_DATASOURCE_URL = "jdbc:mysql://localhost:3306/testshop"
$env:SPRING_DATASOURCE_USERNAME = "your_database_user"
$env:SPRING_DATASOURCE_PASSWORD = "your_database_password"
~~~

Replace the example credentials with your own values. The configured database and its tables must already exist.

Connection settings are defined in [application.properties](src/main/resources/application.properties). Environment variables override the packaged values.

### 3. Start the application

After configuring the database and initial data:

~~~bash
sh ./mvnw spring-boot:run
~~~

Windows PowerShell:

~~~powershell
.\mvnw.cmd spring-boot:run
~~~

The default HTTP port is `8080`. Open:

- [Login](http://localhost:8080/login)
- [Registration](http://localhost:8080/register)

The application has no explicit controller mapping for the root URL `/`.

### 4. Build a runnable JAR

~~~bash
sh ./mvnw clean verify
java -jar target/cartshop_master-0.0.1-SNAPSHOT.jar
~~~

On Windows, use `.\mvnw.cmd clean verify` for the build. The JAR command is the same.

The context test starts Spring and requires a usable database configuration. Keep the connection environment variables set when building or running the application.

## Main routes

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/login` | Login page |
| POST | `/authenticateTheUser` | Process the login form; `username` contains the email address |
| POST | `/logout` | Log out |
| GET | `/register` | Registration page |
| POST | `/addClient` | Create a customer account |
| GET | `/home` | Show viewed products or the fallback product selection |
| POST | `/search` | Search using `keyword` |
| POST | `/productDetails` | Show the product identified by `productId` and its provider offers |
| GET | `/card` | Show the current customer's active cart |
| POST | `/addCardItem` | Add `productId`, `providerId`, and `quantity` to the cart |
| POST | `/removeItem` | Remove the item identified by `cardId` |
| POST | `/addOrder` | Create orders from the active cart |
| GET | `/orders` | Show the current customer's order history |
| GET | `/accessDenied` | Access-denied page |

Login and registration are publicly accessible. Shopping routes require authentication, and `/home` has an additional role check. Form submissions use Spring Security's session and CSRF handling.

Route names, including `/card`, match the current [controllers](src/main/java/com/oenastech/controller/).

## Tests

Run the existing tests with:

~~~bash
sh ./mvnw test
~~~

Windows PowerShell:

~~~powershell
.\mvnw.cmd test
~~~

The repository currently contains one `@SpringBootTest` context-loading test in [CartShopApplicationTests](src/test/java/com/oenastech/CartShopApplicationTests.java). It does not contain dedicated tests for the shopping workflows.

## Implementation notes

- **Roles:** Role initialization, authority loading, and storefront role names need to be made consistent. The current registration flow can fail when roles are absent, and the storefront's role check can hide content from a customer.
- **Cart removal:** Removal currently uses the submitted item ID without checking ownership or whether the item belongs to an order.
- **Viewed products:** The selection logic has list-boundary errors for some datasets and stores request-related state in service fields.
- **Shipping:** Shipping-policy data is modeled and displayed, but shipping fees are not calculated or populated on orders. The current `shippingDate` stores a formatted creation-time value.
- **Validation and amounts:** Server-side form validation is incomplete. Monetary values currently use `Float`.
- **Configuration:** Local database credentials should be supplied externally. The current source also contains console logging of customer objects.

These details are reflected in the [security configuration](src/main/java/com/oenastech/securityconfig/RestApiSecurity.java), [application services](src/main/java/com/oenastech/service/), and [storefront template](src/main/resources/templates/home.html).
