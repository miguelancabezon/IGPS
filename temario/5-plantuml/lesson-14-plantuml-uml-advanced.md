# PlantUML - UML - Part 2

## Use Case Diagrams and State Diagrams

## Table of Contents

- [Use Case Diagram](#use-case-diagram)
  - [Use Cases](#use-cases)
    - [Use Case Descriptions](#use-case-descriptions)
  - [Actors](#actors)
  - [Packages and System Boundaries](#packages-and-system-boundaries)
  - [Relationships Between Use Cases](#relationships-between-use-cases)
  - [Alternative Syntax](#alternative-syntax)
    - [Changing Arrow Directions](#changing-arrow-directions)
    - [Relationship Labels](#relationship-labels)
- [State Diagrams](#state-diagrams)
  - [Simple States](#simple-states)
  - [Transitions, Events, and Actions](#transitions-events-and-actions)
  - [Composite States](#composite-states)
  - [States with Long Descriptions](#states-with-long-descriptions)
  - [Forks and Joins](#forks-and-joins)
  - [Conditionals](#conditionals)
- [Resources](#resources)
- [Bibliography](#bibliography)

---

## Use Case Diagram

<a id="use-case-diagram"></a>

A **use case diagram** is a visual representation that shows how external actors interact with a system and what functionalities the system provides.

These diagrams make it possible to identify functional requirements from the perspective of users and other systems that interact with it. They are especially useful during the early stages of design, as they help clarify the scope of the system and communicate its functionalities.

### Use Cases

<a id="use-cases"></a>

A **use case** describes a functionality or set of interactions that allows an actor to achieve a goal by using the system.

It does not simply represent an isolated action; rather, it describes what an actor can accomplish through the system.

In PlantUML, a use case can be defined in two ways:

- Write the name of the use case inside parentheses. Example: `(Browse products)`.
- Use the reserved keyword `usecase`. Example: `usecase "Browse products"`.

You can also assign an alias using the reserved keyword `as`. The alias allows you to reference the use case later when defining its relationships.

**Example:**

```plantuml
@startuml

(Browse products)
(Place order) as (UC2)
usecase UC3
usecase (Manage\naccount) as UC4

@enduml
```

In this example, both ways of declaring use cases are used. The alias allows you to establish relationships with an element without having to repeat its full description.

#### Use Case Descriptions

<a id="use-case-descriptions"></a>

We can add longer descriptions to use cases by using text strings enclosed in quotation marks.

PlantUML allows us to use separators to organize the information within the description:

- `--`
- `..`
- `==`
- `__`

Titles can also be included between certain separators.

**Example:**

```plantuml
@startuml

usecase UC1 as "This use case supports
descriptions across multiple lines.

--
It also allows us to add separators
to organize the information.

==
We can include different sections.

..Conclusion..
This makes it easier to document
more complex use cases."

@enduml
```

This feature is useful when we want to provide more context about the functionality being represented.

### Actors

<a id="actors"></a>

**Actors** represent the external roles that interact with the system or with one of its use cases.

An actor does not have to be a person. It can also represent another computer system, a device, or any external element that exchanges information with the system.

In PlantUML, actors can be declared in two ways:

- Write their name between two colons. Example: `:User:`.
- Use the reserved keyword `actor`. Example: `actor Administrator`.

You can also assign an alias using `as`.

**Example:**

```plantuml
@startuml

actor User
actor "Main Administrator" as Admin
actor "External Payment System" as Payment

(Browse catalog) as Browse
(Manage application) as Manage
(Process payment) as Process

User --> Browse
Admin --> Manage
Payment --> Process

@enduml
```

#### Changing the Actor Style

We can modify the visual representation of actors using `skinparam actorStyle`.

The most common styles are:

- `skinparam actorStyle awesome`: uses an alternative representation of the actor.
- `skinparam actorStyle hollow`: uses a hollow representation of the actor.
- If no style is specified, the classic stick-figure representation is used.

**Example:**

```plantuml
@startuml

skinparam actorStyle awesome

actor User
actor Administrator

(Access the system) as Access
(Manage users) as Manage

User --> Access
Administrator --> Manage

@enduml
```

The style is applied to the actors in the diagram. It can be changed by modifying the value of `actorStyle`.

### Packages and System Boundaries

<a id="packages-and-system-boundaries"></a>

We can use the reserved keyword `package` to group actors or use cases that belong to the same context or functional area of the system.

We can also use `rectangle` to represent the system boundary and show which functionalities are part of it.

**Example:**

```plantuml
@startuml

left to right direction

actor Customer as cust
actor Chef as chef
actor "Food Critic" as critic

rectangle "Restaurant System" {

    package "Order Management" {
        usecase "Browse menu" as UC1
        usecase "Place order" as UC2
        usecase "Pay for order" as UC3
    }

    package "Internal Management" {
        usecase "View orders" as UC4
        usecase "Update order status" as UC5
    }

    usecase "Publish review" as UC6
}

cust --> UC1
cust --> UC2
cust --> UC3

chef --> UC4
chef --> UC5

critic --> UC6

@enduml
```

In this example:

- The rectangle represents the system we are modeling.
- The packages group related use cases.
- The actors are placed outside the system boundary because they represent external elements.
- The relationships show which functionalities each actor can use.

### Relationships Between Use Cases

<a id="relationships-between-use-cases"></a>

In addition to relationships between actors and use cases, UML allows us to establish relationships between different use cases.

The most common ones are `include` and `extend`.

#### Inclusion (`<<include>>`)

The **inclusion** relationship allows the behavior of one use case to be incorporated into another. It is used when a functionality must execute another common or reusable functionality.

In PlantUML, it is represented by a dashed arrow and the `<<include>>` label.

**Example:**

```plantuml
@startuml

actor Customer

usecase "Place order" as Order
usecase "Check availability" as Check

Customer --> Order

Order .> Check : <<include>>

@enduml
```

In this example, checking product availability is required in order to place an order.

#### Extension (`<<extend>>`)

The **extension** relationship allows optional or conditional behavior to be added to another use case.

It is used when an additional functionality is only executed under certain circumstances, without being a mandatory part of the main flow.

In PlantUML, it is represented by a dashed arrow and the `<<extend>>` label.

**Example:**

```plantuml
@startuml

actor Customer

usecase "Place order" as Order
usecase "Apply discount coupon" as Coupon

Customer --> Order

Coupon .> Order : <<extend>>

@enduml
```

In this example, a customer can place an order without using a discount coupon. However, if they have one, they can add this additional behavior.

**Important:** the direction of the relationships is different:

- `<<include>>`: starts from the main use case and points to the included use case.
- `<<extend>>`: starts from the extending use case and points to the base use case.

### Alternative Syntax

<a id="alternative-syntax"></a>

PlantUML allows us to customize different aspects of use case diagrams, such as the direction of relationships and the labels displayed on them.

#### Changing Arrow Directions

<a id="changing-arrow-directions"></a>

We can change the direction of arrows using the reserved keywords `left`, `right`, `up`, and `down`.

**Example:**

```plantuml
@startuml

actor User

User -left-> (Case on the left)
User -right-> (Case on the right)
User -up-> (Case above)
User -down-> (Case below)

@enduml
```

We can also set the overall diagram orientation using `left to right direction`, which arranges the elements from left to right.

**Example:**

```plantuml
@startuml

left to right direction

actor User
User --> (Log in)
User --> (View profile)
User --> (Log out)

@enduml
```

#### Relationship Labels

<a id="relationship-labels"></a>

As with other PlantUML diagrams, we can add labels to relationships using `:` followed by the text we want to display.

To insert line breaks within a label, we can use `\n`.

**Example:**

```plantuml
@startuml

actor User
actor "Main Administrator" as Admin

User --> (Log in)
User --> (Use the application) : Authorized access

Admin ---> (Manage the application) : Manages users\n and settings

@enduml
```

To learn more about use case diagrams, you can consult the [official PlantUML documentation](https://plantuml.com/use-case-diagram).

---

## State Diagrams

<a id="state-diagrams"></a>

**State diagrams** provide a visual representation of the different states an object or entity can be in, as well as the transitions between those states.

They are essential for modeling the **dynamic behavior of systems**, as they show how an entity responds to different events over time.

These diagrams allow us to represent the life cycle of an object or entity, making its behavior easier to understand, design, and document.

For example, an order can go through different states during its life cycle: pending, confirmed, prepared, shipped, and delivered.

### Simple States

<a id="simple-states"></a>

A state represents a situation an object or entity is in for a period of time.

In PlantUML, `[*]` is used to represent the initial and final points of a state diagram.

Transitions between states are represented by arrows, usually using the `-->` syntax.

**Example:**

```plantuml
@startuml

hide empty description

[*] --> Pending
Pending --> InProgress
InProgress --> Completed
Completed --> [*]

@enduml
```

In this example:

- `[*]` represents the initial point of the diagram.
- `Pending`, `InProgress`, and `Completed` are states.
- The arrows represent the transitions between them.
- The second `[*]` represents the end of the life cycle.

We can add a description to a state using `:`:

```plantuml
@startuml

[*] --> InProgress

InProgress : The order is being prepared
InProgress : Waiting for confirmation

InProgress --> Completed

Completed --> [*]

@enduml
```

With `hide empty description`, we can represent states as simple boxes, avoiding the display of an empty description compartment.

### Transitions, Events, and Actions

<a id="transitions-events-and-actions"></a>

A **transition** represents the movement from one state to another. It usually occurs in response to an event.

We can add information to a transition using a label after `:`.

A label can include:

- An event that triggers the transition.
- A condition that must be met, written inside square brackets.
- An action performed during the transition, separated by `/`.

**Example:**

```plantuml
@startuml

[*] --> Pending

Pending --> Confirmed : confirmOrder()
Confirmed --> Prepared : [paymentValidated]
Prepared --> Shipped : shipOrder() / generateLabel()

Shipped --> Delivered : confirmDelivery()

Delivered --> [*]

@enduml
```

In this example, the order changes its state when certain events occur and the necessary conditions are met.

### Composite States

<a id="composite-states"></a>

A **composite state** is a state that contains other states within it. It is used to represent more complex behaviors and organize the diagram hierarchically.

To create a composite state, use the reserved keyword `state`, followed by the state name and a block enclosed in curly braces `{}`.

**Example:**

```plantuml
@startuml

[*] --> Configuration

state Configuration {

    [*] --> ValueSelection

    ValueSelection --> Preview : evaluateValue()

    Preview --> ValueSelection : rejectChange()

    Preview --> Saved : confirmChange()

    Saved --> [*]
}

Configuration --> [*] : finishConfiguration()

@enduml
```

In this example:

- `Configuration` is a composite state.
- `ValueSelection`, `Preview`, and `Saved` are its internal states.
- The internal initial point indicates where the behavior within the composite state begins.
- The internal final point indicates when that behavior ends.

### States with Long Descriptions

<a id="states-with-long-descriptions"></a>

We can also use longer names and descriptions for states.

To do this, we can use `state` together with a label enclosed in quotation marks and assign it an alias using `as`.

**Example:**

```plantuml
@startuml

scale 600 width

[*] --> State1

State1 --> State2 : Success
State1 --> [*] : Cancelled

State2 --> Processing : Success
State2 --> [*] : Cancelled

state Processing {

    state "Accumulate data over\na long period of time" as AccumulateData
    state "Process data" as ProcessData

    AccumulateData : Receiving new data

    [*] --> AccumulateData

    AccumulateData --> AccumulateData : New data

    AccumulateData --> ProcessData : Sufficient data

    ProcessData --> [*] : Processing completed
}

Processing --> Processing : Failure
Processing --> [*] : Success / Save result

@enduml
```

In this example, the `Processing` state contains two internal states:

- `AccumulateData`: receives information over a period of time.
- `ProcessData`: performs the processing once enough data is available.

The composite state allows us to group both behaviors under the same context.

### Forks and Joins

<a id="forks-and-joins"></a>

When we want to split a flow into several paths that execute in parallel, we can use the pseudostates `<<fork>>` and `<<join>>`.

- `<<fork>>`: splits a transition into several concurrent paths.
- `<<join>>`: synchronizes several concurrent paths before continuing with a single transition.

**Example:**

```plantuml
@startuml

left to right direction

state fork <<fork>>

[*] --> fork : receiveRequest()

fork --> ValidateData
fork --> ValidateDocumentation

ValidateData --> DataValidated : OK
ValidateDocumentation --> DocumentationValidated : OK

state join <<join>>

DataValidated --> join
DocumentationValidated --> join

join --> RequestApproved
RequestApproved --> [*]

@enduml
```

In this example:

1. A request is received.
2. The process is divided into two tasks that execute in parallel.
3. The data and documentation are validated.
4. Both tasks must finish before the process can continue.
5. The request is approved once both validations are complete.

### Conditionals

<a id="conditionals"></a>

A **conditional** allows the flow to be directed towards different states depending on whether certain conditions are met.

In PlantUML, the `<<choice>>` stereotype is used to represent a decision point.

Conditions are written inside square brackets `[]` on the transitions leaving the decision point.

**Example:**

```plantuml
@startuml

state decision <<choice>>

state "Request age" as RequestAge
state "Underage" as Underage
state "Adult" as Adult

[*] --> RequestAge

RequestAge --> decision

decision --> Underage : [age < 18]
decision --> Adult : [age >= 18]

Underage --> [*]
Adult --> [*]

@enduml
```

In this example:

1. The user's age is requested.
2. The flow reaches the decision point.
3. If the age is below 18, the flow moves to the `Underage` state.
4. If the age is 18 or above, the flow moves to the `Adult` state.

Conditions inside square brackets allow us to represent the rules that determine which transition will be executed.

To learn more about state diagrams, you can consult the [official PlantUML documentation](https://plantuml.com/state-diagram).

---

## Resources

<a id="resources"></a>

- [PlantUML Online Editor](https://editor.plantuml.com): allows you to write PlantUML code and visualize the generated diagrams.
- [Official PlantUML Documentation - Use Case Diagrams](https://plantuml.com/use-case-diagram): syntax, actors, relationships, and use case diagram examples.
- [Official PlantUML Documentation - State Diagrams](https://plantuml.com/state-diagram): syntax, simple and composite states, transitions, forks, and conditionals.

## Bibliography

<a id="bibliography"></a>

1. [PlantUML - Use Case Diagrams](https://plantuml.com/use-case-diagram)
2. [PlantUML - State Diagrams](https://plantuml.com/state-diagram)
3. [PlantUML - Language Reference Guide](https://pdf.plantuml.net/PlantUML_Language_Reference_Guide_es.pdf)
4. [OMG - Unified Modeling Language (UML)](https://www.omg.org/spec/UML/)
