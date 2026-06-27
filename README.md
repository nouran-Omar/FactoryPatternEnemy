# Factory Design Pattern in Java

This repository provides a clear implementation of the **Factory Design Pattern** in Java. The Factory Pattern is a creational pattern that provides a way to create objects without exposing the creation logic to the client and allows the client to use a common interface to create objects of different types.

[![Java](https://img.shields.io/badge/Language-Java-blue.svg?style=for-the-badge&logo=java)](https://www.java.com)
[![Pattern](https://img.shields.io/badge/Pattern-Creational-purple.svg?style=for-the-badge)]()

---

## 🎯 What is the Factory Pattern?

The Factory Pattern defines an interface for creating an object, but lets subclasses decide which class to instantiate. The Factory Method lets a class defer instantiation to subclasses. This is useful when a class cannot anticipate the class of objects it must create.

### The Problem It Solves

Imagine you are developing a game with different types of enemies (`Goblin`, `Orc`, `Dragon`). If your main game logic directly creates these objects (e.g., `new Goblin()`), your code becomes tightly coupled to the concrete enemy classes. If you want to add a new enemy type, you have to modify the main logic everywhere you create enemies.

### The Solution

The Factory Pattern solves this by introducing a "factory" object. The client code calls the factory method, passing in a parameter (like a string or enum) that specifies the type of object needed. The factory then handles the instantiation and returns a fully created object that conforms to a common interface.

1.  **Product:** The common interface for the objects the factory will create (e.g., `Enemy`).
2.  **ConcreteProduct:** The actual classes that implement the `Product` interface (e.g., `Goblin`, `Orc`).
3.  **Creator (Factory):** A class that contains the factory method. This method takes a parameter and returns a `Product` object.

---

## 📂 Project Structure

This project demonstrates the pattern by creating an `EnemyFactory` that produces different types of enemies for a game.

```
src
├── Enemy.java                // The Product interface.
├── Goblin.java               // A ConcreteProduct.
├── Orc.java                  // Another ConcreteProduct.
├── EnemyFactory.java         // The Creator (Factory) class.
└── Game.java                 // The Main/Client class that uses the factory.
```

### How It Works

- The `Game` (client) needs to create an enemy.
- Instead of calling `new Goblin()`, it calls `EnemyFactory.createEnemy("goblin")`.
- The `EnemyFactory` contains the logic (`if/else` or `switch`) to decide which concrete enemy class to instantiate based on the input string.
- It returns a `Goblin` object, but cast as an `Enemy`. The `Game` class only knows it has an `Enemy` object and can call methods like `attack()` without knowing the specific type.

---

## 🚀 How to Run

1.  **Navigate to the source directory:**

    ```bash
    cd src
    ```

2.  **Compile all Java files:**

    ```bash
    javac *.java
    ```

3.  **Run the `Game` class:**
    ```bash
    java Game
    ```

### Expected Output

The output will show that the factory has successfully created different enemy types, and each is performing its specific action.

```
Goblin attacks with a rusty dagger!
Orc attacks with a giant club!
Unknown enemy type.
```

---
