# Digital-Vending-Machine-using-Logism

A digital vending machine designed as a **college academic project** using Logisim-evolution. The project demonstrates how digital logic circuits can be used to simulate a basic vending machine, including product selection, coin input, balance calculation, purchase validation and change calculation.

## About the Project

The circuit simulates a vending machine that accepts different coin values and allows users to select from three products: A, B and C.

It keeps track of the inserted money, checks whether the available balance is sufficient for the selected product, and produces the appropriate purchase and dispensing signals.

The project was created to understand the practical application of digital electronics and logic circuit design.

## Components Used

The circuit uses the following components in Logisim-evolution:

- **Logic Gates:** AND, OR and NOT gates for decision-making and control logic.
- **Register:** Stores the current balance.
- **Adder:** Adds the value of inserted coins to the existing balance.
- **Comparator:** Checks whether the available balance is sufficient for a purchase.
- **Subtractor:** Calculates the change after a purchase.
- **Multiplexer:** Selects the appropriate data based on the input signals.
- **Splitter:** Separates and combines individual bits.
- **LEDs:** Indicate product selection, dispensing and purchase status.
- **Hexadecimal Displays:** Show numerical values.
- **Clock and Reset:** Control the circuit's operation and reset the stored balance.
- **Input and Output Pins:** Represent coin inputs, product selection and machine outputs.

## Software Used

- **Logisim-evolution v5.0.0** – Used to design, connect and simulate the digital logic circuit.

## How It Works

1. **Product Selection:** The user selects one of the three available products (A, B or C).

2. **Coin Input:** The machine accepts simulated coin inputs of ₹5, ₹10 and ₹20.

3. **Balance Calculation:** The adder calculates the updated balance, while the register stores the current amount.

4. **Price Comparison:** The comparator checks whether the inserted amount is enough to purchase the selected product.

5. **Purchase Validation:** The circuit generates signals indicating whether the purchase can proceed or whether the balance is insufficient.

6. **Product Dispensing:** When the purchase conditions are satisfied, the corresponding product dispensing signal is activated.

7. **Change Calculation:** The subtractor calculates the remaining amount after the purchase.

8. **Reset:** The reset input can be used to clear the stored balance.

## Result

A working digital vending machine circuit was designed and simulated using Logisim-evolution.

The circuit demonstrates coin input, balance storage and calculation, product selection, purchase validation, dispensing signals and change calculation through interconnected digital logic components.

## Project Type

College Academic Project – Digital Electronics

## Project File

Open `DigitalVendingMachine.circ` using Logisim-evolution v5.0.0 to view and simulate the circuit.
