# Class Diagram
<img width="3333" height="1887" alt="Class Diagram 345" src="https://github.com/user-attachments/assets/b4faf2b1-2317-41b6-8e18-5cb39e3852eb" />


# Domain Model
<img width="1904" height="1343" alt="Domain Model 345" src="https://github.com/user-attachments/assets/b4ed5788-22bf-459d-929c-4a7d505d272b" />



# ER Diagram


# Use Case Diagram
---

<img width="762" height="671" alt="UseCaseDiagramSOEN345 (1)" src="https://github.com/user-attachments/assets/24fb8174-9098-46ab-85bc-187d500048b2" />

# Use Case Scenarios


## 1. Register

| Field | Description |
|-------|------------|
| **Primary Actor** | Customer |
| **Description** | Allows a new customer to create an account in the system |
| **Preconditions** | User is not logged in; User has a valid email address |
| **Postconditions** | Customer account is created; Customer can log in |
| **Inputs** | Name, Email, Password |
| **Main Success Scenario** | 1. Customer opens registration page <br> 2. Customer enters required information <br> 3. System validates inputs <br> 4. System creates account <br> 5. System sends confirmation |

---

## 2. View Events

| Field | Description |
|-------|------------|
| **Primary Actor** | Customer |
| **Description** | Allows the customer to view all upcoming events |
| **Preconditions** | None |
| **Postconditions** | Customer can view event details |
| **Inputs** | None |
| **Main Success Scenario** | 1. Customer selects "View Events" <br> 2. System retrieves events <br> 3. System displays events |

---

## 3. Search Events

| Field | Description |
|-------|------------|
| **Primary Actor** | Customer |
| **Description** | Allows customer to search events by name, date, or location |
| **Preconditions** | Events exist in the system |
| **Postconditions** | Customer sees filtered results |
| **Inputs** | Search criteria |
| **Main Success Scenario** | 1. Customer enters search criteria <br> 2. System filters events <br> 3. System displays matching events |

---

## 4. Make Reservation

| Field | Description |
|-------|------------|
| **Primary Actor** | Customer |
| **Description** | Allows customer to reserve tickets for an event |
| **Preconditions** | Customer is logged in; Event exists; Tickets available |
| **Postconditions** | Reservation created; Tickets allocated; Confirmation sent |
| **Inputs** | Number of tickets |
| **Main Success Scenario** | 1. Customer selects event and quantity <br> 2. System verifies availability <br> 3. System creates reservation <br> 4. System allocates tickets <br> 5. System sends confirmation |

---

## 5. Cancel Reservation

| Field | Description |
|-------|------------|
| **Primary Actor** | Customer |
| **Description** | Allows customer to cancel an existing reservation |
| **Preconditions** | Customer has existing reservation |
| **Postconditions** | Reservation canceled; Ticket availability updated; Confirmation sent |
| **Inputs** | Reservation ID |
| **Main Success Scenario** | 1. Customer selects reservation <br> 2. System confirms cancellation <br> 3. System cancels reservation <br> 4. System updates ticket availability <br> 5. System sends confirmation |

---

## 6. Add Event

| Field | Description |
|-------|------------|
| **Primary Actor** | Administrator |
| **Description** | Allows admin to add a new event |
| **Preconditions** | Administrator is logged in |
| **Postconditions** | Event created and available |
| **Inputs** | Event details |
| **Main Success Scenario** | 1. Admin selects "Add Event" <br> 2. Admin enters details <br> 3. System creates event |

---

## 7. Edit Event

| Field | Description |
|-------|------------|
| **Primary Actor** | Administrator |
| **Description** | Allows admin to update event details |
| **Preconditions** | Event exists; Administrator is logged in |
| **Postconditions** | Event details updated |
| **Inputs** | Event ID, Updated fields |
| **Main Success Scenario** | 1. Admin selects event <br> 2. Admin updates details <br> 3. System saves changes |

---

## 8. Cancel Event

| Field | Description |
|-------|------------|
| **Primary Actor** | Administrator |
| **Description** | Allows admin to cancel an event |
| **Preconditions** | Event exists; Administrator logged in |
| **Postconditions** | Event canceled |
| **Inputs** | Event ID |
| **Main Success Scenario** | 1. Admin selects event <br> 2. System cancels event |

---
