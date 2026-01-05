# TP32 - Event Sourcing with Axon Framework

## 📋 Description

Event Sourcing and CQRS pattern implementation using Axon Framework. Stores all changes as events, enabling complete audit trail and temporal queries.

## 🛠️ Technologies

| Technology | Purpose |
|------------|--------|
| Java 17+ | Programming Language |
| Axon Framework | Event Sourcing |
| Spring Boot | Application Framework |
| Event Store | Event Persistence |
| PostgreSQL | Read Model |

## 📁 Project Structure

```
TP32-Microservices/
├── jenkins2/
│   ├── car/                   # Car aggregate
│   │   ├── controllers/
│   │   ├── commands/          # Command handlers
│   │   ├── events/            # Domain events
│   │   └── aggregate/
│   ├── client/                # Client aggregate
│   └── gateway/
└── README.md
```

## 📊 CQRS Flow

1. **Command** → Validate & Execute
2. **Event** → Store in Event Store
3. **Projection** → Update Read Model
4. **Query** → Read from Projection

## 🚀 Getting Started

```bash
git clone https://github.com/CHAKRAhossam/TP32_ArchitectureMS.git
cd TP32_ArchitectureMS
mvn spring-boot:run
```

## 👤 Author

**CHAKRA Hossam**

## 📸 Screenshots
<img width="1605" height="438" alt="image" src="https://github.com/user-attachments/assets/e09af049-6563-4f47-82f9-801afdab125e" />
<img width="1358" height="798" alt="image" src="https://github.com/user-attachments/assets/899be026-03de-4241-9f5c-7faa0c50427b" />
<img width="1555" height="794" alt="image" src="https://github.com/user-attachments/assets/ee461384-db15-40bd-ad2d-9ad38b36299b" />
<img width="1663" height="758" alt="image" src="https://github.com/user-attachments/assets/95b5eba5-0842-4e6c-a708-1e120d241d26" />
<img width="602" height="225" alt="image" src="https://github.com/user-attachments/assets/789215b3-3f3d-4077-a693-b1b36467df03" />
<img width="626" height="173" alt="image" src="https://github.com/user-attachments/assets/1d54939a-51dc-41d2-8917-fe4ada8836a1" />
<img width="1350" height="772" alt="image" src="https://github.com/user-attachments/assets/423ab15b-43d4-406b-bb29-39c82b0f1d66" />
