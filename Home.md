
# APB3 Master & Slave VIP

## What is this?

This project contains a **simple APB3 Verification IP (VIP)** written in **SystemVerilog using UVM**.
It provides:

* An **APB3 Master VIP** to generate bus transactions
* An **APB3 Slave VIP** to respond like a peripheral

The VIP is used to verify **APB3-based designs** such as peripherals and bridges.

---

## APB3 Protocol (Scope)

This VIP follows the **AMBA APB3 protocol**.

### Supported Signals

* `PCLK`, `PRESETn`
* `PADDR`
* `PSEL`
* `PENABLE`
* `PWRITE`
* `PWDATA`
* `PRDATA`
* `PREADY`
* `PSLVERR`

Only **APB3** is supported (no APB4/APB5 signals).

---

## APB3 Master VIP

### What does it do?

* Acts like an **APB3 bus master**
* Sends **read and write transactions** to the DUT

### Main Responsibilities

* Drive setup and access phases
* Wait for `PREADY`
* Support back-to-back transfers
* Generate random or directed traffic

### Components

* Sequencer
* Driver
* Monitor
* Coverage

---

## APB3 Slave VIP

### What does it do?

* Acts like an **APB3 peripheral**
* Responds to master requests

### Main Responsibilities

* Return read data
* Accept write data
* Insert wait states
* Generate error responses using `PSLVERR`

### Components

* Driver
* Monitor
* Optional scoreboard
* Coverage

---

## Protocol Checking

The VIP includes **basic protocol checks**, such as:

* `PSEL` before `PENABLE`
* Stable address/control during access
* `PREADY` valid only in access phase

These checks help catch APB3 violations early.

---

## Functional Coverage

Coverage is collected for:

* Read vs write
* Address ranges
* Wait states
* Error responses

This helps ensure good verification quality.

---

## How is it used?

* Verify APB3 peripherals (UART, GPIO, Timer)
* Verify APB3 masters
* Verify AHB-to-APB3 bridges
* Use in UVM-based testbenches

---

## Tools Used

* **SystemVerilog**
* **UVM**
* Works with **VCS 
* Debug with **Verdi 

---

