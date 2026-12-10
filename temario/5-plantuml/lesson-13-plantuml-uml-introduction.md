# PlantUML - UML - Part 1

## Object Diagrams

## Table of Contents

- [What is UML?](#what-is-uml)
- [What is PlantUML?](#what-is-plantuml)
- [Object Diagram](#object-diagram)
  - [Basic Syntax](#basic-syntax)
  - [Attributes and Values](#attributes-and-values)
  - [Relationships Between Objects](#relationships-between-objects)
    - [Associations and Links](#associations-and-links)
    - [Composition](#composition)
    - [Aggregation](#aggregation)
  - [Multiplicity or Cardinality](#multiplicity-or-cardinality)
  - [Complete Example](#complete-example)
- [Relationships Between Classes and Interfaces](#relationships-between-classes-and-interfaces)
- [Recommendations](#recommendations)
- [Resources](#resources)
- [Bibliography](#bibliography)

---

![UML](../../images/uml-img.jpg "UML")

---

## What is UML?

UML (*Unified Modeling Language*) is a standard modeling language used to visualize, specify, design, and document systems.

It is a graphical language that makes it possible to represent different aspects of a system, such as its structure, behavior, components, processes, and relationships.

UML is used as a reference blueprint to understand and communicate how a system is organized before and during its development.

It is important to bear in mind that **UML is not a programming language**. Its purpose is to facilitate the analysis, design, and documentation of systems through different types of diagrams.

## What is PlantUML?

PlantUML is a tool that allows you to create diagrams using a simple text-based language. Based on written instructions, it automatically generates graphical representations of different types of UML diagrams.

Its main advantages include:

- It allows you to create diagrams without having to use complex graphical tools.
- It makes diagrams easier to maintain through text-based code.
- It allows diagrams to be integrated into technical documentation.
- It supports different types of UML diagrams, such as class, object, sequence, activity, and use case diagrams.

To generate a diagram, the `@startuml` and `@enduml` tags are normally used to delimit the diagram's content.

## Object Diagram

An **object diagram** is a graphical representation of the instances in a system and the relationships between them at a given point in time.

It provides a snapshot of the system's structure, including specific objects, the values of their attributes, and the links between them.

In UML, it is considered a type of *structural diagram*. It is used to represent concrete examples of how instances of the classes defined in a system are related.

In object-oriented programming (OOP), object diagrams make it possible to visualize specific objects created from classes. They can also be useful for representing examples of data structures and information models.

### Difference Between Class Diagrams and Object Diagrams

Although both diagrams represent structural elements of a system, they serve different purposes:

| Class Diagram | Object Diagram |
|:---|:---|
| Represents classes and interfaces. | Represents specific instances of classes. |
| Shows attributes and methods defined in classes. | Shows specific values of an object's attributes. |
| Defines relationships between classes. | Shows links between objects at a given point in time. |
| Describes the overall structure of the system. | Represents a specific situation within the system. |

For example, a `Customer` class defines the characteristics that customers in the system will have. An `ana : Customer` object represents a specific customer, with its own values for attributes such as name or email address.

### Basic Syntax

We can start creating objects by using the reserved word `object`:

```plantuml
@startuml
object firstObject
object "My second object" as o2
@enduml
```

In this example:

- `object` allows you to declare an instance.
- `firstObject` is the name of the first object.
- `"My second object"` sets the name that will be displayed in the diagram.
- `as o2` allows you to assign an alias to use that object in other instructions.

We can also indicate the class to which an instance belongs by using the `objectName : ClassName` notation:

​
```plantuml
@startuml
object "ana : Customer" as ana
object "order01 : Order" as order01
@enduml
```

In this case, `ana` is an instance of the `Customer` class, while `order01` is an instance of the `Order` class.

### Attributes and Values

Objects can contain attributes with specific values. To declare them, we can use the `:` symbol followed by the object name and the attribute:

​```plantuml
@startuml
object user

user : name = "Ana"
user : age = 25
user : active = true
@enduml
​```

It is also possible to group all attributes inside curly braces `{}`:

​```plantuml
@startuml
object "ana : Customer" as ana {
    name = "Ana"
    age = 25
    active = true
}
@enduml
​```

In this example, we can see that the `ana` object contains three attributes with specific values.

This feature makes it possible to represent specific situations within the system and to better understand the state of its objects.

### Relationships Between Objects

Object diagrams also allow us to represent the links between different instances.

PlantUML provides different symbols for drawing these relationships. Some of them are also used in class diagrams, although it is important to distinguish their meaning depending on the type of diagram.

#### Associations and Links

An association between classes defines a structural relationship that may exist between their instances. In an object diagram, links represent the specific relationships that exist between those instances at a given point in time.

We can represent a link using a line:

​```plantuml
@startuml
object "ana : Customer" as ana
object "order01 : Order" as order01

ana -- order01 : places
@enduml
​```

We can also use an arrow to visually indicate the direction of the relationship:

​```plantuml
@startuml
object "mechanic01 : Mechanic" as mechanic
object "tool01 : Tool" as tool

mechanic --> tool : uses
@enduml
​```

A relationship label is added using `:`, followed by the text we want to display.

#### Composition

**Composition** represents a whole-part relationship with a strong dependency between the two elements. The part is tied to the lifecycle of the element that contains it and, in the model, cannot exist independently of it.

In PlantUML, it is represented by the `*--` symbol.

**Example:**

​```plantuml
@startuml
object "order01 : Order" as order
object "line01 : OrderLine" as line

order *-- line : contains
@enduml
​```

In this example, `order` represents the composite element and `line` represents one of its parts.

The relationship is represented by a filled diamond placed at the end representing the whole.

#### Aggregation

**Aggregation** represents a whole-part relationship that is weaker than composition. The part can exist independently of the element that groups it.

In PlantUML, it is represented by the `o--` symbol.

**Example:**

​```plantuml
@startuml
object "team01 : Team" as team
object "player01 : Player" as player

team o-- player : groups
@enduml
​```

In this example, the team groups a player, but the player can exist independently of the team.

The relationship is represented by a hollow diamond placed at the end representing the whole.

![UML Relationships](../../images/relations-in-uml.png "UML Relationships")

**Important:** composition and aggregation express whole-part relationships. In an object diagram, they can be used to represent the corresponding concrete links for those relationships. Their meaning must be correctly defined in the model.

### Multiplicity or Cardinality

The **multiplicity** of a relationship indicates how many instances of a class can participate in an association with an instance of another class.

It is represented by values or ranges placed at the ends of the relationship. Each end can have its own multiplicity.

The most common multiplicities are:

| Multiplicity | Meaning |
|:---:|---|
| `1` | Exactly one. |
| `0..1` | Zero or one. |
| `0..*` | Zero or many. |
| `1..*` | One or many. |
| `n..m` | From `n` to `m` instances. |

For example, in a relationship between customers and orders:

- A customer can have zero or many orders.
- Each order belongs to exactly one customer.

This type of constraint is normally defined in the class diagram, where the multiplicity of the association is established.

**Example of multiplicity in a class diagram:**

​```plantuml
@startuml
class Customer
class Order

Customer "1" -- "0..*" Order : places
@enduml
​```

In this example:

- The `Customer` end has a multiplicity of `1`: each order is associated with exactly one customer.
- The `Order` end has a multiplicity of `0..*`: a customer can have zero or many orders.

It is important to distinguish between the multiplicity defined in an association in the model and the links shown in an object diagram. The object diagram shows the relationships that exist in a specific situation, while multiplicity establishes the permitted limits for those relationships.

### Complete Example

Let's represent a small order management system. A customer can place several orders, and each order can contain one or more order lines.

​```plantuml

@startuml
object "ana : Customer" as ana {
    name = "Ana"
    email = "ana@example.com"
}

object "order01 : Order" as order01 {
    number = "P-001"
    status = "Prepared"
}

object "order02 : Order" as order02 {
    number = "P-002"
    status = "Pending"
}

object "line01 : OrderLine" as line01 {
    product = "Keyboard"
    quantity = 1
}

object "line02 : OrderLine" as line02 {
    product = "Mouse"
    quantity = 2
}

ana -- order01 : places
ana -- order02 : places

order01 *-- line01 : contains
order02 *-- line02 : contains
@enduml
​```

In this diagram, we can see:

- An `ana` object representing a specific customer.
- Two objects of type `Order`, each with its own attributes and values.
- Two links representing the orders placed by the customer.
- Two `OrderLine` objects that are part of their respective orders through composition.

This example shows how an object diagram can represent a specific situation within a system, including instances, their values, and their relationships.

## Relationships Between Classes and Interfaces

Some symbols found in PlantUML documentation are mainly used to represent relationships between classes and interfaces. Although PlantUML also allows them to be drawn in object diagrams, their conceptual meaning belongs to the class model.

For this reason, it is important not to confuse them with links between instances.

### Generalization or Inheritance

**Generalization** represents an inheritance relationship between elements. A specialized element inherits the characteristics and behavior of a more general element.

In object-oriented programming, it allows specific classes to be defined based on a base class, reusing its attributes and methods while also making it possible to add or specialize functionality.

In PlantUML, it is represented by `<|--`.

**Example:**

​```plantuml
@startuml
class BankAccount
class SavingsAccount
class InvestmentAccount

BankAccount <|-- SavingsAccount
BankAccount <|-- InvestmentAccount
@enduml
​```

In this example, `SavingsAccount` and `InvestmentAccount` inherit from `BankAccount`.

### Realization or Implementation

**Realization** represents how a concrete class provides an implementation of the operations defined by an interface or abstract specification.

In programming, it makes it possible to establish a contract that the classes implementing the interface must fulfill, providing their own implementation of the defined methods.

In PlantUML, it is represented by `<|..`.

**Example:**

​```plantuml
@startuml
interface Vehicle {
    + run()
}

class Car {
    + run()
    - numWheels = 4
}

class Boat {
    + run()
    - hasSails = true
}

class Plane {
    + run()
    - altitude = 10000
}

Vehicle <|.. Car
Vehicle <|.. Boat
Vehicle <|.. Plane
@enduml
​```

In this example, `Vehicle` defines an interface implemented by the `Car`, `Boat`, and `Plane` classes.

### Dependency

**Dependency** represents a relationship in which one element uses or needs another to perform a particular task. A change to the element being depended on may affect the dependent element.

In PlantUML, dependency relationships are commonly represented using:

- `-->`: dependency relationship.
- `..>`: dashed dependency relationship.

**Example in a class diagram:**

​```plantuml
@startuml
class PaymentService
class PaymentGateway

PaymentService ..> PaymentGateway : uses
@enduml
​```

In this example, `PaymentService` depends on `PaymentGateway` to perform an operation.

## Recommendations

When creating diagrams with PlantUML, it is worth keeping the following recommendations in mind:

1. **Use descriptive names:** object names and their relationships should make the diagram easy to understand.
2. **Distinguish classes from objects:** classes define general structures, while objects represent specific instances.
3. **Represent actual values:** object attributes should show values that help explain the situation being represented.
4. **Avoid unnecessary relationships:** include only the links that are relevant to explaining the system.
5. **Add labels:** use labels to clarify the meaning of relationships.
6. **Keep diagrams readable:** avoid including too many elements in a single diagram.
7. **Use the appropriate diagram:** reserve inheritance and implementation for class diagrams, and use object diagrams to represent specific instances and links.

## Resources

- [Official PlantUML Editor](https://editor.plantuml.com): allows you to write PlantUML code and view the generated diagrams.
- [Official PlantUML Documentation - Object Diagrams](https://plantuml.com/es/object-diagram): syntax reference and examples for creating object diagrams.
- [Official PlantUML Documentation - Class Diagrams](https://plantuml.com/es/class-diagram): reference for representing classes, interfaces, and their relationships.

## Bibliography

1. [PlantUML - Object Diagram](https://plantuml.com/es/object-diagram)
2. [PlantUML - Class Diagram](https://plantuml.com/es/class-diagram)
3. [OMG - Unified Modeling Language (UML)](https://www.omg.org/spec/UML/)
