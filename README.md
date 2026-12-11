# OOP_Assignment1_28536
NDAHIMANA Gate Sagai
# Tax Administration Management System (TAMS)

**Java | Object-Oriented Programming | Console-Based Application**

A terminal-driven Tax Administration Management System built as a hands-on Java Object-Oriented Programming (OOP) project at the Adventist University of Central Africa (AUCA).

---

## Overview

The **Tax Administration Management System (TAMS)** is a Java console application created to model core revenue administration workflows, including taxpayer onboarding, tax obligations, filings, assessments, payments, late penalties, refunds, and tax clearance approvals.

This software highlights real-world implementation of Object-Oriented Programming concepts—such as encapsulation, abstraction, inheritance, interfaces, polymorphism, constructor chaining, object references, custom exception handling, and strict input validation.

Built strictly for academic training, the application uses simulated tax policies, rates, thresholds, and figures. It does not reflect actual statutory tax laws.

---

## Features

- **Taxpayer Enrollment:** Register both individual citizens and corporate entities with verified identification and contact details.
- **Revenue Officer Administration:** Onboard tax officers and control their assigned roles, active statuses, and financial approval thresholds.
- **Tax Category Setup:** Define and maintain various tax types, percentage rates, and filing schedules.
- **Tax Obligation Tracking:** Assign tax obligations while verifying filing periods, due dates, and taxpayer eligibility.
- **Tax Filing & Declarations:** Submit tax returns, validate declared amounts, and automatically flag overdue submissions.
- **Tax Assessments:** Generate, audit, confirm, or void tax assessments.
- **Payment Processing:** Log full or partial settlements while blocking duplicate transaction references and excess payments.
- **Late Penalty Computation:** Compute simulated fines for overdue tax filings.
- **Refund Processing:** Initiate and authorize tax refunds strictly against confirmed overpayments and officer approval limits.
- **Tax Clearance Issuance:** Evaluate and issue clearance certificates based on compliance history and zero outstanding debt.
- **Record Lookup & Modification:** Query records via system ID or TIN and edit permitted fields.
- **Account Statements:** Display comprehensive financial statements and transaction logs per taxpayer.
- **System Reporting:** Produce analytical summaries of stored entities and financial totals.
- **Polymorphism Showcase:** Illustrate runtime polymorphism through `TaxParty[]` and `Identifiable[]` arrays.

---

## OOP Concepts Demonstrated

| Concept | Implementation |
| :--- | :--- |
| **Encapsulation** | Class attributes are kept `private` with controlled getter and setter access. |
| **Abstraction** | Base blueprints are defined through abstract classes (`TaxParty` and `RegisteredTaxpayer`). |
| **Inheritance** | Specialized individual and corporate classes inherit shared properties and methods from parent taxpayer classes. |
| **Hierarchical Inheritance** | Multiple concrete taxpayer subclasses branch out from `RegisteredTaxpayer`. |
| **Interfaces** | `Identifiable` and `Validatable` enforce standardized behavioral contracts across unrelated classes. |
| **Polymorphism** | Distinct subclass instances are processed uniformly via parent references and interface arrays. |
| **Constructor Chaining** | Subclass constructors invoke `super()` to properly initialize inherited fields. |
| **Object References** | Dependent entities store direct references to live Java objects rather than unvalidated raw IDs. |
| **Exception Handling** | Purpose-built custom exceptions catch bad inputs, missing entities, duplicates, and domain rule breaches. |
| **Input Validation** | Enforces strict checks on formats, dates, monetary values, workflow states, references, and console entries. |

---

## System Architecture

The codebase is organized into modular Java packages:

```text
28536/
└── src/
    └── 
            ├── interfaces/
            │   ├── Identifiable.java
            │   └── Validatable.java
            │
            ├── abstracts/
            │   ├── TaxParty.java
            │   └── RegisteredTaxpayer.java
            │
            ├── individualtaxpayer/
            ├── corporatetaxpayer/
            ├── revenueofficer/
            ├── taxtype/
            ├── taxobligation/
            ├── taxdeclaration/
            ├── taxassessment/
            ├── taxpayment/
            ├── penalty/
            ├── taxrefund/
            ├── taxclearance/
            │
            ├── exceptions/
            │   ├── ValidationException.java
            │   ├── DuplicateRecordException.java
            │   ├── RecordNotFoundException.java
            │   └── ...
            │
            └── main/
                └── Main.java
