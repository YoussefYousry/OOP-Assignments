# Smart Delivery Management System - Assignment 02

A simple Python console application that extends Assignment 01 with **three shipment types** using inheritance: Standard, Express, and International.

Written in the style of **BCS103 Lab 6**: classes, `__init__`, `self`, private fields, and getter/setter methods.

**You enter one delivery center name and exactly 3 shipments**, one of each type, in this order: Standard -> Express -> International.

---

## 1. Requirements

- Python **3.8 or newer**. No extra packages.

```bash
python --version
```

If Python is missing, install it from <https://www.python.org/downloads/> and **tick "Add python.exe to PATH"**. On Windows you can also use `py` instead of `python`.

---

## 2. Run It

Open a terminal in the folder that contains `Assignment02.py`, then:

```bash
python Assignment02.py
```

---

## 3. Sample Data (matches the assignment's expected output)

**Delivery Center Name:** `Cairo Center`

| Field | 1. Standard | 2. Express | 3. International |
|-------|-------------|-----------|------------------|
| Tracking Code | `SH001` | `SH002` | `SH003` |
| Description | `Laptop` | `Mobile Phone` | `Television` |
| Weight (KG) | `3` | `2` | `8` |
| Delivery Fee (EGP) | `80` | `60` | `120` |
| Destination City | `Cairo` | `Giza` | `Berlin` |
| Street | `Tahrir` | `Nile` | `Main Street` |
| Building Number | `10` | `20` | `5` |
| Extra Fee (EGP) | - | `30` | - |
| Destination Country | - | - | `Germany` |
| Customs Fee (EGP) | - | - | `100` |

Then:

- Tracking code to **search**: `SH003`
- Tracking code to **remove**: `SH002`

### Full sample session

```text
Enter Delivery Center Name:
Cairo Center

--- Standard Shipment ---
Tracking Code: SH001
Description: Laptop
Weight (KG): 3
Delivery Fee (EGP): 80
Destination City: Cairo
Street: Tahrir
Building Number: 10

--- Express Shipment ---
... (same fields)
Extra Fee (EGP): 30

--- International Shipment ---
... (same fields)
Destination Country: Germany
Customs Fee (EGP): 100

Shipment Added Successfully.
Shipment Added Successfully.
Shipment Added Successfully.

=============================================
Delivery Center : Cairo Center
=============================================
Standard Shipment
Tracking Code       : SH001
Description         : Laptop
Weight              : 3 KG
Delivery Fee        : 80.00 EGP
Destination         : Cairo
Delivery Address    : 10 Tahrir, Cairo
Estimated Cost      : 95.00 EGP
---------------------------------------------
Express Shipment
Tracking Code       : SH002
Description         : Mobile Phone
Weight              : 2 KG
Delivery Fee        : 60.00 EGP
Destination         : Giza
Delivery Address    : 20 Nile, Giza
Estimated Cost      : 100.00 EGP
Extra Fee           : 30.00 EGP
---------------------------------------------
International Shipment
Tracking Code       : SH003
Description         : Television
Weight              : 8 KG
Delivery Fee        : 120.00 EGP
Destination         : Berlin
Delivery Address    : 5 Main Street, Berlin
Estimated Cost      : 260.00 EGP
Destination Country : Germany
Customs Fee         : 100.00 EGP
---------------------------------------------

Enter a tracking code to search: SH003

Shipment found:
International Shipment
...

Enter a tracking code to remove: SH002
Shipment Removed Successfully.

Remaining Shipments:
(SH001 and SH003 only)
```

**Check the costs:**

| Shipment | Formula | Calculation | Result |
|----------|---------|-------------|--------|
| SH001 Standard | Fee + Weight x 5 | 80 + 3 x 5 | **95 EGP** |
| SH002 Express | Fee + Weight x 5 + Extra Fee | 60 + 2 x 5 + 30 | **100 EGP** |
| SH003 International | Fee + Weight x 5 + Customs Fee | 120 + 8 x 5 + 100 | **260 EGP** |

Same numbers as the assignment's expected output.

### More tests

| Test | Type | Expected |
|------|------|----------|
| Search a missing code | `XYZ999` | `Shipment not found.` |
| Remove a missing code | `XYZ999` | `Shipment not found.` |
| Negative extra/customs fee | `-1` | `Invalid: the number must be 0 or more. Try again.` |
| Zero extra/customs fee | `0` | Accepted |
| Empty country | *(press Enter)* | `Invalid: this value cannot be empty. Try again.` |
| Weight zero | `0` | `Invalid: the number must be greater than 0. Try again.` |

The tracking code search is **exact** (`SH003`, not `sh003`).

---

## 4. Code Design

```text
              DeliveryAddress
                    ^  (has-a)
                    |
               Shipment  (parent)
     get_estimated_cost() = fee + weight*5
        /             |              \
StandardShipment  ExpressShipment  InternationalShipment
 (nothing new)     + extra_fee       + destination_country
                                     + customs_fee

DeliveryCenter  --holds up to 20-->  Shipment
```

### How each requirement is met

| Requirement | Code |
|-------------|------|
| Reuse Shipment + validation | `Shipment` (description, weight, fee, destination checked in setters) |
| `StandardShipment` inherits, nothing new | `class StandardShipment(Shipment)` |
| `ExpressShipment` + `ExtraFee >= 0` | `get_extra_fee()` / `set_extra_fee()` |
| Express cost override | `get_estimated_cost()` = fee + weight x 5 + extra fee |
| `InternationalShipment` + country (not empty) + `CustomsFee >= 0` | getters/setters for both |
| International cost override | `get_estimated_cost()` = fee + weight x 5 + customs fee |
| Constructors initialize inherited + new members | `super().__init__(...)`, then the new fields |
| DeliveryCenter: CenterName + private array of 20 | `center_name`, `__shipments = [None] * 20` |
| Indexer + AddShipment kept | `__getitem__`, `__setitem__`, `add_shipment()` |
| RemoveShipment -> `True` / `False` | `remove_shipment()` |
| PrintAllShipments | `print_all_shipments()` |
| Main steps 1-11 | `main()`, each step commented |

### OOP concepts

- **Inheritance:** the three types reuse `Shipment` with `super()`.
- **Overriding / polymorphism:** each type overrides `get_estimated_cost()` and `print_shipment()`; `print_all_shipments()` calls the same method and each type behaves its own way.
- **Encapsulation:** private fields (`__weight`, `__shipments`) changed only through validated setters.
- **Class relationships:** a Shipment *has a* DeliveryAddress; a DeliveryCenter *holds* shipments.
