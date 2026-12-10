# Smart Delivery Management System - Assignment 01

A simple Python console application for a delivery company. It stores shipments with their delivery addresses and prices, prints them, and searches them by tracking code.

Written in the style of **BCS103 Lab 6**: classes, `__init__`, `self`, private fields, and getter/setter methods.

**You enter exactly 3 shipments** ("Read data for three shipments from the user"). There is one delivery center.

---

## 1. Requirements

- Python **3.8 or newer**. No extra packages.

```bash
python --version
```

If Python is missing, install it from <https://www.python.org/downloads/> and **tick "Add python.exe to PATH"**. On Windows you can also use `py` instead of `python`.

---

## 2. Run It

Open a terminal in the folder that contains `Assignment01.py`, then:

```bash
python Assignment01.py
```

---

## 3. Sample Data (copy this)

| Field | Shipment 1 | Shipment 2 | Shipment 3 |
|-------|-----------|-----------|-----------|
| Tracking Code | `SH001` | `SH002` | `SH003` |
| Description | `Laptop` | `Mobile Phone` | `Television` |
| Weight (KG) | `3` | `2` | `8` |
| Delivery Fee (EGP) | `80` | `60` | `120` |
| City | `Cairo` | `Giza` | `Alexandria` |
| Street | `Tahrir` | `Nile` | `Corniche` |
| Building Number | `10` | `20` | `30` |

Then search for `SH002`.

### Full sample session

```text
--- Shipment 1 of 3 ---
Tracking Code: SH001
Description: Laptop
Weight (KG): 3
Delivery Fee (EGP): 80
City: Cairo
Street: Tahrir
Building Number: 10
Shipment Added Successfully.

--- Shipment 2 of 3 ---
...
Shipment Added Successfully.

--- Shipment 3 of 3 ---
...
Shipment Added Successfully.

========== All Shipments ==========
Tracking Code  : SH001
Description    : Laptop
Weight         : 3 KG
Delivery Fee   : 80.00 EGP
Destination    : 10 Tahrir, Cairo
Estimated Cost : 95.00 EGP
-----------------------------------
Tracking Code  : SH002
Description    : Mobile Phone
Weight         : 2 KG
Delivery Fee   : 60.00 EGP
Destination    : 20 Nile, Giza
Estimated Cost : 70.00 EGP
-----------------------------------
Tracking Code  : SH003
Description    : Television
Weight         : 8 KG
Delivery Fee   : 120.00 EGP
Destination    : 30 Corniche, Alexandria
Estimated Cost : 160.00 EGP
-----------------------------------

Enter a tracking code to search: SH002
Tracking Code  : SH002
Description    : Mobile Phone
Weight         : 2 KG
Delivery Fee   : 60.00 EGP
Destination    : 20 Nile, Giza
Estimated Cost : 70.00 EGP

========== DeliveryAddress Copy Behavior ==========
address1: 10 Tahrir, Giza
address2: 10 Tahrir, Giza
Both changed, because a class object is copied by reference, not by value.
```

**Check the costs** (Estimated Cost = Delivery Fee + Weight x 5):

| Shipment | Calculation | Result |
|----------|-------------|--------|
| SH001 | 80 + 3 x 5 | **95 EGP** |
| SH002 | 60 + 2 x 5 | **70 EGP** |
| SH003 | 120 + 8 x 5 | **160 EGP** |

### More tests

| Test | Type | Expected |
|------|------|----------|
| Search a missing code | `XYZ999` | `Shipment not found.` |
| Empty description | *(press Enter)* | `Invalid: this value cannot be empty. Try again.` |
| Weight as text | `abc` | `Invalid: please enter a number. Try again.` |
| Weight zero or negative | `0` or `-3` | `Invalid: the number must be greater than 0. Try again.` |
| Building number with decimals | `10.5` | `Invalid: please enter a whole number. Try again.` |

The tracking code search is **exact** (`SH002`, not `sh002`).

---

## 4. Code Design

| Class | What it does |
|-------|--------------|
| `DeliveryAddress` | City, street, building number. `get_full_address()` returns one string. |
| `Shipment` | Private fields with getters and setters, validation, `get_estimated_cost()`, `update_delivery_fee()`, `print_shipment()`. |
| `DeliveryCenter` | Private list of 10 shipments, indexer (`center[0]`), `add_shipment()`. |

### How each requirement is met

| Requirement | Code |
|-------------|------|
| Private fields | `__tracking_code`, `__description`, `__weight`, `__delivery_fee` |
| TrackingCode read-only | `get_tracking_code()` only, no setter |
| Description read/write + validation | `get_description()` / `set_description()` (not empty) |
| Weight read/write + validation | `get_weight()` / `set_weight()` (greater than 0) |
| DeliveryFee public getter, private setter | `get_delivery_fee()` / `__set_delivery_fee()` |
| Destination public | `self.destination` (a `DeliveryAddress`) |
| EstimatedCost calculated | `get_estimated_cost()` = fee + weight x 5 |
| UpdateDeliveryFee only if > 0 | `update_delivery_fee()` |
| Indexer (get returns `None` / set does nothing if invalid) | `__getitem__` / `__setitem__` |
| AddShipment first free slot, `True`/`False` | `add_shipment()` |
| Copy behaviour | `address2 = address1` then change `address2` |

The small `read_text()`, `read_number()` and `read_whole_number()` functions only read console input and ask again when the value is invalid.
