# employee_payroll.py

A Python program that demonstrates abstract classes and inheritance using different types of employees.

## How it works

The program defines an abstract base class `Employee` with an abstract method `earnings()`. Each subclass implements `earnings()` in a different way, depending on how the employee is paid.

## Classes

| Class | Description | Earnings Formula |
| --- | --- | --- |
| `Employee` | Abstract base class | Abstract method |
| `SalariedEmployee` | Employee with a fixed salary | `salary` |
| `HourlyEmployee` | Employee paid by the hour | `hourlywage * hoursworked` |
| `CommissionEmployee` | Employee paid by commission | `sales * rate` |
| `BasePlusCommissionEmployee` | Employee with salary + commission | `salary + (sales * rate)` |

## Features

- Uses `ABC` and `@abstractmethod` from the `abc` module
- Demonstrates inheritance with `super().__init__()`
- Demonstrates polymorphism through the `earnings()` method
- Each employee has a name, surname, and social security number

## How to run

```bash
python employee_payroll.py
