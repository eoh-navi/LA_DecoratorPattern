# LA_DecoratorPattern
# Bank Account System – Decorator Pattern in Java

## About the Project

This project is a simple Java application that demonstrates the **Decorator Design Pattern** through a bank account system.

It uses a basic Savings Account as the main account and allows additional features to be added through different account decorators, such as GSave and UpSave.

Each decorator provides its own interest rate and additional benefits without modifying the original Savings Account class.

## Design Pattern Used

**Decorator Pattern**

The Decorator Pattern is a structural design pattern that allows additional features or behaviors to be added to an existing object without modifying its original implementation.

In this project, GSave and UpSave wrap an existing BankAccount object and provide their own account type, interest rate, and benefits.

## Project Structure

| Class | Description |
|---|---|
| `BankAccount` | Interface defining the methods for bank account information, interest rates, balances, and benefits. |
| `BankAccountDecorator` | Interface that extends BankAccount and provides a method for setting the wrapped bank account. |
| `SavingsAccount` | Basic implementation of a savings account with a default interest rate of 1.0%. |
| `GSave` | Decorator that provides a 2.5% interest rate and GCash Transfer benefit. |
| `UpSave` | Decorator that provides a 4.0% interest rate and an insurance benefit. |
| `Cimb` | Main class that demonstrates the different account configurations. |

## Account Features

| Account Type | Interest Rate | Benefits |
|---|---:|---|
| Savings Account | 1.0% | Standard Savings Account |
| GSave | 2.5% | GCash Transfer |
| UpSave | 4.0% | With Insurance |

*Note: These interest rates and benefits are fixed example values used for demonstrating the Decorator Pattern. They do not represent verified actual bank offerings.*

## Example Calculation

The program uses an example starting balance of P10,000.00.

| Account Type | Starting Balance | Balance with Interest |
|---|---:|---:|
| Savings Account | P10,000.00 | P10,100.00 |
| GSave | P10,000.00 | P10,250.00 |
| UpSave | P10,000.00 | P10,400.00 |

The interest is calculated using the following formula:

**New Balance = Starting Balance + (Starting Balance × Interest Rate / 100)**

## How the Decorator Pattern Works

1. `SavingsAccount` serves as the original bank account.
2. `GSave` wraps the original account and adds its own interest rate and benefit.
3. `UpSave` also wraps the original account and provides a different interest rate and benefit.
4. The program displays the account information, interest rate, computed balance, and benefits.

In the main program, GSave and UpSave are demonstrated separately using the same original Savings Account.

## How to Run

**Prerequisites:**
- Java Development Kit (JDK) installed.
- A Java IDE or terminal.

**Using the terminal:**

1. Clone the repository:

```bash
git clone https://github.com/eoh-navi/LA_DecoratorPattern.git
```

2. Navigate to the project folder:

```bash
cd LA_DecoratorPattern
```

3. Navigate to the Java source folder:

```bash
cd DecoratorPattern
```

4. Compile the Java files:

```bash
javac *.java
```

5. Run the application:

```bash
java Cimb
```

## Key Concepts Demonstrated

- Interfaces and abstraction
- Object composition
- Inheritance through interfaces
- Method overriding
- Encapsulation
- Structural Design Patterns
- Adding features through decorators

## Purpose

This project was created as a practical demonstration of the Decorator Design Pattern using Java. It shows how different account features and behaviors can be added to an existing bank account without directly modifying its original implementation.
