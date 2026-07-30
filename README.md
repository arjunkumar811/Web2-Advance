# Web2-Advance

### Backend Communiction

## Types of backend communication
1. Synchronous Communication (Request → Wait for Response)
2. Asynchronous Communication
3. REST API Communication
4. WebSocket Communication
5. Message Queue
6. Publish–Subscribe (Pub/Sub)
7. Database Communication
8. gRPC Communication
9. Event-Driven Communication



# Scaling Backend Servers

## 1. Vertically (Scale Up)

Instead of hiring more employees, you hire one super-fast employee.

### Example

```text
Server
CPU = 2 cores
RAM = 4 GB

↓

CPU = 16 cores
RAM = 64 GB
```

---

## 2. Horizontal Scaling (Scale Out)

Instead of one super employee...

Hire more employees.

### Example

```text
Customers
      │
      ▼
+----------------------+
|   Manager            |
+----------------------+
   │      │      │
   ▼      ▼      ▼
Emp1   Emp2   Emp3
```




