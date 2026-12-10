
# Software Quality

## Table of Contents

- [Software Quality Fundamentals](#fundamentals "Go to Software Quality Fundamentals")
  - [What Do We Mean by Software Quality?](#quality-definition "Go to What Do We Mean by Software Quality?")
  - [Product Quality Characteristics](#quality-stats "Go to Product Quality Characteristics")
- [SOLID Principles and Best Practices](#solid "Go to SOLID Principles and Best Practices")
  - [Single Responsibility Principle (SRP)](#solid-1 "Go to Single Responsibility Principle (SRP)")
  - [Open/Closed Principle (OCP)](#solid-2 "Go to Open/Closed Principle (OCP)")
  - [Liskov Substitution Principle (LSP)](#solid-3 "Go to Liskov Substitution Principle (LSP)")
  - [Interface Segregation Principle (ISP)](#solid-4 "Go to Interface Segregation Principle (ISP)")
  - [Dependency Inversion Principle (DIP)](#solid-5 "Go to Dependency Inversion Principle (DIP)")
  - [Other Best Practices](#other "Go to Other Best Practices")
    - [DRY - Don't Repeat Yourself](#other-dry "Go to DRY - Don't Repeat Yourself")
    - [KISS - Keep It Simple, Stupid](#other-kiss "Go to KISS - Keep It Simple, Stupid")
    - [YAGNI - You Aren't Gonna Need It](#other-yagni "Go to YAGNI - You Aren't Gonna Need It")
- [Quality Metrics](#metrics "Go to Quality Metrics")
  - [Cyclomatic Complexity](#metrics-1 "Go to Cyclomatic Complexity")
  - [Code Coverage](#metrics-2 "Go to Code Coverage")
  - [Code Duplication](#metrics-3 "Go to Code Duplication")
  - [Final Calculation - Maintainability Index](#metrics-4 "Go to Final Calculation - Maintainability Index")

---

## Software Quality Fundamentals

### What Do We Mean by Software Quality?

Software quality is the degree to which a product meets established requirements and provides value to all stakeholders (customers, shareholders, ...).

**Quality Environments or Perspectives**

1. **Product Quality**: The software itself.
2. **Process Quality**: How the software is developed.
3. **Quality in Use**: The end-user experience.

**Why Is Software Quality Important?**

- Lower costs: Bugs found in production are 100 times more expensive to fix than those found during development.
- Security: Vulnerabilities can compromise sensitive data.
- Reputation: Quality software = satisfied customers.
- Maintainability: Quality code is easier to maintain and evolve.
- Productivity: Fewer bugs = more time for new features.

But **who defines the level of quality?**

The ISO/IEC 25010 standard is an international standard developed and promoted by the International Organization for Standardization (ISO). This standard also proposes a set of characteristics that define product quality:

### Product Quality Characteristics

1. **Functional Suitability**: The software works correctly.
2. **Performance Efficiency**: The software is scalable and consumes as few resources as possible (CPU, memory, ...).
3. **Compatibility**: Coexistence with other systems.
4. **Usability**: Operability, user error protection, user interface aesthetics, accessibility, ...
5. **Reliability**: Availability, recoverability, ...
6. **Security**: Confidentiality, integrity, ...
7. **Maintainability**: Reusability, modifiability, ...
8. **Portability**: Adaptability, ...

**Internal Quality vs. External Quality**

*Internal Quality (developer's perspective)*

```java
// BAD: Poor internal quality
public class UserService {
    public void doStuff(String u, String p) {
        // Difficult-to-understand code
        if(u!=null&&p!=null&&p.length()>5) {
            // Complex, undocumented logic
            db.save(u,p); // Which db? Where does it come from?
        }
    }
}
```

```java
// GOOD: Good internal quality
/**
 * Service for managing user operations
 */
public class UserService {
    private final UserRepository userRepository;
    private final PasswordValidator passwordValidator;

    public UserService(UserRepository userRepository,
                      PasswordValidator passwordValidator) {
        this.userRepository = userRepository;
        this.passwordValidator = passwordValidator;
    }

    /**
     * Registers a new user in the system
     * @param username Unique username
     * @param password Password (minimum 6 characters)
     * @throws IllegalArgumentException if the parameters are invalid
     */
    public void registerUser(String username, String password) {
        validateUsername(username);
        validatePassword(password);

        User user = new User(username, hashPassword(password));
        userRepository.save(user);
    }

    private void validateUsername(String username) {
        if (username == null || username.trim().isEmpty()) {
            throw new IllegalArgumentException("Username cannot be empty");
        }
    }

    private void validatePassword(String password) {
        if (!passwordValidator.isValid(password)) {
            throw new IllegalArgumentException(
                "Password must be at least 6 characters");
        }
    }

    private String hashPassword(String password) {
        // Secure hashing implementation
        return BCrypt.hashpw(password, BCrypt.gensalt());
    }
}
```

*External Quality (user's perspective)*

- Performance: The app responds quickly.
- Security: Data is protected.
- Usability: The interface is intuitive.
- Reliability: The app does not crash.

**Relationship**

Good internal quality tends to lead to good external quality, BUT good external quality does not necessarily mean that internal quality is good.

## SOLID Principles and Best Practices

The SOLID principles are five fundamental rules for high-quality object-oriented design. The acronym is made up of the following words:

1. **S**ingle Responsibility Principle (SRP): A class should have only one responsibility.
2. **O**pen/Closed Principle (OCP): Open for extension, closed for modification.
3. **L**iskov Substitution Principle (LSP): Objects of a subclass should be replaceable with objects of its superclass.
4. **I**nterface Segregation Principle (ISP): Clients should not depend on interfaces they do not use.
5. **D**ependency Inversion Principle (DIP): Depend on abstractions, not on concrete implementations.

### Single Responsibility Principle (SRP)

**Bad Example**

```java
// ❌ BAD: Multiple responsibilities
public class User {
    private String username;
    private String email;

    // Responsibility 1: Data management
    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }

    // Responsibility 2: Validation
    public boolean validateEmail() {
        return email.contains("@");
    }

    // Responsibility 3: Persistence
    public void saveToDatabase() {
        // Direct SQL code
        Connection conn = DriverManager.getConnection("...");
        // INSERT INTO users...
    }

    // Responsibility 4: Notifications
    public void sendWelcomeEmail() {
        // Email-sending code
    }
}
```

**Good Example**

```java
// ✅ GOOD: One responsibility per class
public class User {
    private final String username;
    private final Email email;

    public User(String username, Email email) {
        this.username = username;
        this.email = email;
    }

    public String getUsername() { return username; }
    public Email getEmail() { return email; }
}

public class Email {
    private final String value;

    public Email(String value) {
        if (!isValid(value)) {
            throw new IllegalArgumentException("Invalid email");
        }
        this.value = value;
    }

    private boolean isValid(String email) {
        return email.matches("^[A-Za-z0-9+_.-]+@(.+)$");
    }

    public String getValue() { return value; }
}

public class UserRepository {
    private final DataSource dataSource;

    public void save(User user) {
        try (Connection conn = dataSource.getConnection()) {
            String sql = "INSERT INTO users (username, email) VALUES (?, ?)";
            PreparedStatement stmt = conn.prepareStatement(sql);
            stmt.setString(1, user.getUsername());
            stmt.setString(2, user.getEmail().getValue());
            stmt.executeUpdate();
        } catch (SQLException e) {
            throw new RuntimeException("Error saving user", e);
        }
    }
}

public class EmailService {
    public void sendWelcomeEmail(User user) {
        String subject = "Welcome to our platform!";
        String body = "Hello " + user.getUsername() + "...";
        // Send email
    }
}
```

### Open/Closed Principle (OCP)

**Bad Example**

```java
// ❌ BAD: The class must be modified to add new types
public class PaymentProcessor {
    public void processPayment(String type, double amount) {
        if (type.equals("CREDIT_CARD")) {
            // Process card payment
            System.out.println("Processing credit card: " + amount);
        } else if (type.equals("PAYPAL")) {
            // Process PayPal payment
            System.out.println("Processing PayPal: " + amount);
        } else if (type.equals("BITCOIN")) {
            // Process Bitcoin payment
            System.out.println("Processing Bitcoin: " + amount);
        }
        // ❌ Every new payment method requires modifying this class
    }
}
```

**Good Example**

```java
// ✅ GOOD: Extensible without modification
public interface PaymentMethod {
    void process(double amount);
    String getName();
}

public class CreditCardPayment implements PaymentMethod {
    private final String cardNumber;

    public CreditCardPayment(String cardNumber) {
        this.cardNumber = cardNumber;
    }

    @Override
    public void process(double amount) {
        System.out.println("Processing credit card payment: €" + amount);
        // Card-specific logic
    }

    @Override
    public String getName() { return "Credit Card"; }
}

public class PayPalPayment implements PaymentMethod {
    private final String email;

    public PayPalPayment(String email) {
        this.email = email;
    }

    @Override
    public void process(double amount) {
        System.out.println("Processing PayPal payment: €" + amount);
        // PayPal-specific logic
    }

    @Override
    public String getName() { return "PayPal"; }
}

public class BitcoinPayment implements PaymentMethod {
    private final String walletAddress;

    public BitcoinPayment(String walletAddress) {
        this.walletAddress = walletAddress;
    }

    @Override
    public void process(double amount) {
        System.out.println("Processing Bitcoin payment: €" + amount);
        // Bitcoin-specific logic
    }

    @Override
    public String getName() { return "Bitcoin"; }
}

public class PaymentProcessor {
    public void processPayment(PaymentMethod paymentMethod, double amount) {
        System.out.println("Processing with: " + paymentMethod.getName());
        paymentMethod.process(amount);
        // ✅ Adding new payment methods does not require modifying this class
    }
}

// Usage
public class Main {
    public static void main(String[] args) {
        PaymentProcessor processor = new PaymentProcessor();

        processor.processPayment(new CreditCardPayment("1234-5678"), 100.0);
        processor.processPayment(new PayPalPayment("user@email.com"), 50.0);
        processor.processPayment(new BitcoinPayment("1A2b3C..."), 200.0);

        // ✅ Easy to add new methods without changing existing code
    }
}
```

### Liskov Substitution Principle (LSP)

**Bad Example**

```java
// ❌ BAD: LSP violation
public class Bird {
    public void fly() {
        System.out.println("Flying...");
    }
}

public class Penguin extends Bird {
    @Override
    public void fly() {
        // ❌ Penguins cannot fly!
        throw new UnsupportedOperationException("Penguins can't fly");
    }
}

// Usage problem
public class BirdWatcher {
    public void makeBirdFly(Bird bird) {
        bird.fly(); // ❌ Fails with Penguin!
    }
}
```

**Good Example**

```java
// ✅ GOOD: Correct design
public abstract class Bird {
    public abstract void move();
}

public interface Flyable {
    void fly();
}

public class Sparrow extends Bird implements Flyable {
    @Override
    public void move() {
        fly();
    }

    @Override
    public void fly() {
        System.out.println("Sparrow flying...");
    }
}

public class Penguin extends Bird {
    @Override
    public void move() {
        swim();
    }

    public void swim() {
        System.out.println("Penguin swimming...");
    }
}

// Correct usage
public class BirdWatcher {
    public void observeBird(Bird bird) {
        bird.move(); // ✅ Works for all birds
    }

    public void watchFlight(Flyable flyable) {
        flyable.fly(); // ✅ Only for birds that can fly
    }
}
```

### Interface Segregation Principle (ISP)

**Bad Example**

```java
// ❌ BAD: Interface that is too large
public interface Worker {
    void work();
    void eat();
    void sleep();
    void attendMeeting();
    void writeCode();
}

public class Developer implements Worker {
    @Override
    public void work() { /* work */ }

    @Override
    public void eat() { /* eat */ }

    @Override
    public void sleep() { /* sleep */ }

    @Override
    public void attendMeeting() { /* attend a meeting */ }

    @Override
    public void writeCode() { /* write code */ }
}

public class Robot implements Worker {
    @Override
    public void work() { /* work */ }

    @Override
    public void eat() {
        // ❌ Robots do not eat!
        throw new UnsupportedOperationException();
    }

    @Override
    public void sleep() {
        // ❌ Robots do not sleep!
        throw new UnsupportedOperationException();
    }

    @Override
    public void attendMeeting() { /* can attend */ }

    @Override
    public void writeCode() { /* can program */ }
}
```

**Good Example**

```java
// ✅ GOOD: Segregated interfaces
public interface Workable {
    void work();
}

public interface Eatable {
    void eat();
}

public interface Sleepable {
    void sleep();
}

public interface Attendable {
    void attendMeeting();
}

public interface Programmable {
    void writeCode();
}

public class Developer implements Workable, Eatable, Sleepable, Attendable, Programmable {
    @Override
    public void work() {
        System.out.println("Developer working...");
    }

    @Override
    public void eat() {
        System.out.println("Developer eating...");
    }

    @Override
    public void sleep() {
        System.out.println("Developer sleeping...");
    }

    @Override
    public void attendMeeting() {
        System.out.println("Developer attending meeting...");
    }

    @Override
    public void writeCode() {
        System.out.println("Developer writing code...");
    }
}

public class Robot implements Workable, Attendable, Programmable {
    @Override
    public void work() {
        System.out.println("Robot working...");
    }

    @Override
    public void attendMeeting() {
        System.out.println("Robot attending meeting...");
    }

    @Override
    public void writeCode() {
        System.out.println("Robot writing code...");
    }

    // ✅ No need to implement eat() or sleep()
}
```

### Dependency Inversion Principle (DIP)

**Bad Example**

```java
// ❌ BAD: Tight coupling
public class MySQLDatabase {
    public void save(String data) {
        System.out.println("Saving to MySQL: " + data);
    }
}

public class UserService {
    private MySQLDatabase database = new MySQLDatabase(); // ❌ Directly coupled to MySQL

    public void registerUser(String username) {
        database.save(username);
        // ❌ To switch to PostgreSQL, this class must be modified
    }
}
```

**Good Example**

```java
// ✅ GOOD: Dependency inversion
public interface Database {
    void save(String data);
    String find(String id);
}

public class MySQLDatabase implements Database {
    @Override
    public void save(String data) {
        System.out.println("Saving to MySQL: " + data);
    }

    @Override
    public String find(String id) {
        return "Data from MySQL: " + id;
    }
}

public class PostgreSQLDatabase implements Database {
    @Override
    public void save(String data) {
        System.out.println("Saving to PostgreSQL: " + data);
    }

    @Override
    public String find(String id) {
        return "Data from PostgreSQL: " + id;
    }
}

public class MongoDatabase implements Database {
    @Override
    public void save(String data) {
        System.out.println("Saving to MongoDB: " + data);
    }

    @Override
    public String find(String id) {
        return "Data from MongoDB: " + id;
    }
}

public class UserService {
    private final Database database; // ✅ Dependency injection

    public UserService(Database database) {
        this.database = database;
    }

    public void registerUser(String username) {
        database.save(username);
        // ✅ Works with any Database implementation
    }

    public String getUser(String id) {
        return database.find(id);
    }
}

// Configuration (for example, with Spring)
@Configuration
public class AppConfig {
    @Bean
    public Database database() {
        // ✅ Switching databases only requires changing this configuration
        return new PostgreSQLDatabase();
        // return new MySQLDatabase();
        // return new MongoDatabase();
    }

    @Bean
    public UserService userService(Database database) {
        return new UserService(database);
    }
}
```

### Other Best Practices

#### DRY - Don't Repeat Yourself

**Bad Example**

```java
// ❌ BAD: Duplicated code
public class ReportService {
    public void generatePDFReport(List sales) {
        // Calculate totals
        double total = 0;
        for (Sale sale : sales) {
            total += sale.getAmount();
        }
        // Generate PDF
        System.out.println("PDF Report - Total: " + total);
    }

    public void generateExcelReport(List sales) {
        // Calculate totals (duplicated code)
        double total = 0;
        for (Sale sale : sales) {
            total += sale.getAmount();
        }
        // Generate Excel
        System.out.println("Excel Report - Total: " + total);
    }

    public void generateHTMLReport(List sales) {
        // Calculate totals (duplicated code)
        double total = 0;
        for (Sale sale : sales) {
            total += sale.getAmount();
        }
        // Generate HTML
        System.out.println("HTML Report - Total: " + total);
    }
}
```

**Good Example**

```java
// ✅ GOOD: No duplication
public class ReportService {
    private double calculateTotal(List sales) {
        return sales.stream()
            .mapToDouble(Sale::getAmount)
            .sum();
    }

    public void generatePDFReport(List sales) {
        double total = calculateTotal(sales);
        System.out.println("PDF Report - Total: " + total);
    }

    public void generateExcelReport(List sales) {
        double total = calculateTotal(sales);
        System.out.println("Excel Report - Total: " + total);
    }

    public void generateHTMLReport(List sales) {
        double total = calculateTotal(sales);
        System.out.println("HTML Report - Total: " + total);
    }
}
```

#### KISS - Keep It Simple, Stupid

**Bad Example**

```java
// ❌ BAD: Unnecessary complexity
public class StringUtils {
    public static boolean isNullOrEmpty(String str) {
        if (str != null) {
            if (str.length() > 0) {
                if (!str.trim().isEmpty()) {
                    return false;
                } else {
                    return true;
                }
            } else {
                return true;
            }
        } else {
            return true;
        }
    }
}
```

**Good Example**

```java
// ✅ GOOD: Simple and clear
public class StringUtils {
    public static boolean isNullOrEmpty(String str) {
        return str == null || str.trim().isEmpty();
    }
}
```

#### YAGNI - You Aren't Gonna Need It

**Bad Example**

```java
// ❌ BAD: Premature functionality
public class User {
    private String username;
    private String email;
    private String phone; // Needed now?
    private String address; // Needed now?
    private String socialSecurityNumber; // Needed now?
    private List hobbies; // Needed now?
    private String favoriteColor; // Needed now?

    // 20+ getters/setters that nobody uses yet
}
```

**Good Example**

```java
// ✅ GOOD: Only what is needed now
public class User {
    private String username;
    private String email;

    // More fields will be added when they are actually needed
}
```

---

## Quality Metrics

### Cyclomatic Complexity

Measures the number of independent paths through the code.

```java
// Complexity: 1 (no branches)
public int sum(int a, int b) {
    return a + b;
}

// Complexity: 2 (1 if)
public String getGrade(int score) {
    if (score >= 50) {
        return "Pass";
    } else {
        return "Fail";
    }
}

// Complexity: 4 (3 if statements)
public String getLetterGrade(int score) {
    if (score >= 90) {
        return "A";
    } else if (score >= 80) {
        return "B";
    } else if (score >= 70) {
        return "C";
    } else {
        return "F";
    }
}

// ❌ Complexity: 7 (very high - difficult to test)
public boolean validateUser(String username, String password, boolean isAdmin, int age) {
    if (username != null && !username.isEmpty()) {
        if (password != null && password.length() >= 8) {
            if (isAdmin || age >= 18) {
                if (username.matches("[a-zA-Z0-9]+")) {
                    if (!password.contains(username)) {
                        return true;
                    }
                }
            }
        }
    }
    return false;
}
```

```java
// ✅ Reduced complexity: Refactored
public boolean validateUser(String username, String password, boolean isAdmin, int age) {
    return isUsernameValid(username) && isPasswordValid(password, username) && isAuthorized(isAdmin, age);
}

private boolean isUsernameValid(String username) {
    return username != null && !username.isEmpty() && username.matches("[a-zA-Z0-9]+");
}

private boolean isPasswordValid(String password, String username) {
    return password != null && password.length() >= 8 && !password.contains(username);
}

private boolean isAuthorized(boolean isAdmin, int age) {
    return isAdmin || age >= 18;
}
```

**Complexity Guide**

| Level | Meaning |
|:---:|---|
| 1-10 | Simple, easy to test ✅ |
| 11-20 | Moderately complex ⚠️ |
| 21-50 | Complex, difficult to maintain ❌ |
| 50+ | Untestable, *refactor urgently* |

### Code Coverage

```java
public class Calculator {
    public int divide(int a, int b) {
        if (b == 0) {
            throw new IllegalArgumentException("Cannot divide by zero");
        }
        return a / b;
    }
}

// ❌ Partial coverage: 50%
@Test
public void testDivideSuccess() {
    Calculator calc = new Calculator();
    assertEquals(5, calc.divide(10, 2));
    // Only tests the successful case
}

// ✅ Full coverage: 100%
@Test
public void testDivideSuccess() {
    Calculator calc = new Calculator();
    assertEquals(5, calc.divide(10, 2));
}

@Test
public void testDivideByZero() {
    Calculator calc = new Calculator();
    assertThrows(IllegalArgumentException.class, () -> {
        calc.divide(10, 0);
    });
}
```

**Types of Coverage**

- **Line Coverage**: Percentage of lines executed.
- **Branch Coverage**: Percentage of branches (if/else) executed.
- **Method Coverage**: Percentage of methods executed.

**Recommended Targets**

- Critical projects: 80-90%
- Standard projects: 70-80%
- Experimental projects: 50-70%

### Code Duplication

**With Duplication**

```java
// ❌ Duplication: 80%
public class OrderService {
    public void processOnlineOrder(Order order) {
        validateOrder(order);
        calculateTax(order);
        applyDiscount(order);
        chargePayment(order);
        sendConfirmationEmail(order);
        updateInventory(order);
    }

    public void processPhoneOrder(Order order) {
        validateOrder(order);
        calculateTax(order);
        applyDiscount(order);
        chargePayment(order);
        sendConfirmationEmail(order);
        updateInventory(order); // Same code!
    }
}
```

**Without Duplication**

```java
// ✅ No duplication
public class OrderService {
    public void processOrder(Order order) {
        validateOrder(order);
        calculateTax(order);
        applyDiscount(order);
        chargePayment(order);
        sendConfirmationEmail(order);
        updateInventory(order);
    }
}
```

### Final Calculation - Maintainability Index

\[
MI = 171 - 5.2 \times \ln(\text{Halstead Volume}) - 0.23 \times (\text{Cyclomatic Complexity}) - 16.2 \times \ln(\text{Lines of Code})
\]

> [!NOTE]
> The Halstead Volume is a metric used to calculate software volume.
>
> The formula is: `HV = N * log n`
>
> Where:
>
> - `N = Total number of operators + Total number of operands`
> - `n = Number of unique operators + Number of unique operands`
>
> - **Operands** → Variables and their values.
> - **Operators** → Symbols and reserved words in the programming language.

**Result**

| Level | Meaning |
|:---:|---|
| 85-100 | High maintainability ✅ |
| 65-84 | Medium maintainability ⚠️ |
| 0-64 | Low maintainability ❌ |
