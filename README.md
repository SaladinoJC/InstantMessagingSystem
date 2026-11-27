# 📬 Distributed Instant Messaging System

[![Java](https://img.shields.io/badge/Java-17+-orange.svg)](https://www.oracle.com/java/)

Academic Java project: a distributed instant messaging system with client-server architecture, implementing **passive redundancy**, **data persistence**, **message encryption**, and **active monitoring** to ensure high availability.

---

## 📑 Table of Contents

- [Key Features](#-key-features)
- [System Architecture](#️-system-architecture)
- [Implemented Design Patterns](#-implemented-design-patterns)
- [Technologies and Algorithms](#️-technologies-and-algorithms)
- [System Requirements](#-system-requirements)
- [Installation](#-installation)
- [Configuration](#️-configuration)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Diagrams](#-diagrams)
- [Contributing](#-contributing)

---

## 🚀 Key Features

### 💬 Messaging
- **Real-time chat** between multiple users
- **Contact management** with custom names
- **Persistent conversation history**
- **Visual and sound notifications** for new messages
- **Modern GUI** with dark theme design

### 🔒 Security
- **Message encryption** with algorithms:
  - AES (Advanced Encryption Standard)
  - DES (Data Encryption Standard)
  - Triple DES (3DES)
- User-selectable encryption algorithm and custom key

### 🔄 High Availability
- **Passive redundancy** with primary and secondary servers
- **Active monitor** supervising server status
- **Automatic failover** in case of primary server failure
- **State synchronization** between primary server and monitor
- **Immediate replication** of state changes
- **Periodic ping** every 2 seconds for failure detection

### 💾 Persistence
- **Multiple storage formats**:
  - XML
  - JSON
  - TXT (plain text)
- **Factory Pattern** for DAO management
- **Automatic saving** of messages and contacts

### 🔌 Scalability
- **Dynamic server registration** at runtime
- **Automatic role assignment** (primary/secondary)
- **Automatic resource cleanup** for failed servers

---

## 🏗️ System Architecture

### Main Components
```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│   Client    │◄───────►│   Primary   │◄───────►│   Monitor   │
│   (Swing)   │         │   Server    │         │  (Control)  │
└─────────────┘         └─────────────┘         └─────────────┘
                              ▲ │                       │
                              │ │ State                 │ Ping
                              │ │ Replication           │ (2s)
                              │ ▼                       ▼
                        ┌─────────────┐         ┌─────────────┐
                        │  Secondary  │◄────────│  Secondary  │
                        │   Server    │         │   Server    │
                        └─────────────┘         └─────────────┘
```

### Operation Flow

#### 1. **Message Sending**
```
Client A → Encryption → Primary Server → Monitor Replication → Routing → Client B
```

#### 2. **Failure Detection**
```
Monitor → Ping (every 2s) → Primary Server ❌
       → Select new primary
       → State synchronization
       → Role reassignment
```

#### 3. **Dynamic Server Registration**
```
New Server → Request to Monitor (port 10003)
          → Name and port assignment
          → SECONDARY role
          → Successful registration
```

---

## 🎨 Implemented Design Patterns

### 1. **Strategy Pattern** (Encryption)
```java
CifradoStrategy
    ├── AesStrategy
    ├── DesStrategy
    └── TripleDesStrategy
```
Allows dynamically changing the encryption algorithm without modifying client code.

### 2. **Abstract Factory Pattern** (Persistence)
```java
MensajeDAOFactory
    ├── XMLFactory → XMLMensajeDAO
    ├── JSONFactory → JSONMensajeDAO
    └── TXTFactory → TXTMensajeDAO
```
Facilitates the creation of families of related objects (DAOs) without specifying concrete classes.

### 3. **Observer Pattern** (Notifications)
```java
Observable (InterfazMensajeria)
    └── Observer (Controlador)
```
Automatically notifies state changes (new contacts) to registered observers.

### 4. **MVC Pattern** (General Architecture)
- **Model**: Usuario, Mensaje, Contacto, Chat
- **View**: InterfazMensajeria, MonitorGUI
- **Controller**: Controlador

---

## 🛠️ Technologies and Algorithms

### Encryption
| Algorithm | Key Size | Security |
|-----------|----------|----------|
| **AES** | 128/192/256 bits | High ⭐⭐⭐ |
| **DES** | 56 bits | Low ⭐ (obsolete) |
| **3DES** | 168 bits | Medium ⭐⭐ |

### Communication
- **TCP/IP Sockets** for client-server communication
- **Java object serialization** for data transfer
- **Multithreading** for concurrent connection handling

### System Ports
| Service | Port | Description |
|---------|------|-------------|
| Messages | 10000 | Message sending/receiving |
| Registration | 10001 | User registration and login |
| Directory | 10002 | Query connected users |
| Dynamic Registration | 10003 | New server registration |
| Control S0 | 10004 | Server 0 control |
| Control S1 | 10005 | Server 1 control |
| Control S2-S9 | 10006-10013 | Servers 2-9 control |
| Replication | 10010 | State replication to monitor |

---

## 📋 System Requirements

### Software
- **Java JDK 17+** (recommended 21)
- **IDE** (Eclipse, IntelliJ IDEA, NetBeans)
- **Maven** (optional, if using dependency management)

### Minimum Hardware
- **CPU**: Dual-core 2.0 GHz
- **RAM**: 2 GB
- **Disk**: 100 MB free space

---

## 📥 Installation

### 1. Clone the repository
```bash
git clone https://github.com/SaladinoJC/messaging-system.git
cd messaging-system
```

### 2. Compile the project
```bash
# With Maven
mvn clean compile

# Or manually with javac
javac -d bin src/**/*.java
```

### 3. Configure resources
Make sure you have the `sonido.wav` file in the `resources/` folder for notifications.

---

## ⚙️ Configuration

### Monitor Configuration
```java
// In Main class or startup script
List<Integer> controlPorts = Arrays.asList(10004, 10005, 10006);
Monitor monitor = new Monitor(controlPorts);
```

### Server Configuration
```java
// Initial server (will be assigned as primary)
Servidor servidor1 = new Servidor("S0", 10004);

// Secondary servers
Servidor servidor2 = new Servidor("S1", 10005);
Servidor servidor3 = new Servidor("S2", 10006);
```

### Client Configuration
```java
// User parameters
String nickname = "user1";
String algorithm = "AES"; // "AES", "DES", or "Triple DES"
String key = "mySecretKey123";
int storageType = 2; // 1=XML, 2=JSON, 3=TXT

Usuario usuario = new Usuario(nickname, ip, port, storageType);
InterfazMensajeria interfaz = new InterfazMensajeria(usuario, algorithm, key);
```

---

## 🎮 Usage

### Starting the System

#### 1. **Start the Monitor**
```java
public static void main(String[] args) {
    List<Integer> ports = Arrays.asList(10004, 10005, 10006);
    Monitor monitor = new Monitor(ports);
}
```

#### 2. **Start Servers**
```java
// Terminal 1
Servidor s1 = new Servidor("S0", 10004);

// Terminal 2
Servidor s2 = new Servidor("S1", 10005);

// Terminal 3
Servidor s3 = new Servidor("S2", 10006);
```

The monitor will automatically assign **S0** as primary and the rest as secondary.

#### 3. **Start Clients**
```java
Usuario usuario = new Usuario("Alice", "localhost", 5001, 2);
InterfazMensajeria interfaz = new InterfazMensajeria(usuario, "AES", "key123");
```

### Client Functionalities

#### **Adding Contacts**
1. Click on "Agregar Contacto" (Add Contact)
2. Select user from directory
3. Assign custom name
4. Ready to chat!

#### **Sending Messages**
1. Select contact from list
2. Type message in text area
3. Press Enter or "Enviar" (Send)
4. Message is automatically encrypted before sending

#### **Notifications**
- Contacts with new messages appear marked as **(nuevo)** (new)
- Sound plays when receiving messages
- Unread messages remain marked until opening the chat

### Server Management

#### **Dynamic Server Registration**
```java
// New server requests name and port from monitor
Socket s = new Socket("localhost", 10003);
ObjectOutputStream out = new ObjectOutputStream(s.getOutputStream());
ObjectInputStream in = new ObjectInputStream(s.getInputStream());

out.writeObject("CONSULTA_LIBRES");
List<String> availableNames = (List<String>) in.readObject();
List<Integer> availablePorts = (List<Integer>) in.readObject();

// Request registration with available name and port
out.writeObject("ALTA_SERVIDOR");
out.writeObject(availableNames.get(0)); // e.g., "S3"
out.writeObject(availablePorts.get(0));  // e.g., 10007
```

#### **Failure Simulation**
Simply close the primary server window. The monitor will detect the failure in 2 seconds and automatically promote a secondary server.

---

## 📁 Project Structure
```
messaging-system/
├── src/
│   ├── servidor/
│   │   ├── Monitor.java           # Supervision and failover
│   │   └── Servidor.java          # Primary/secondary server logic
│   ├── mensajeria/
│   │   ├── Mensaje.java           # Message model
│   │   ├── Usuario.java           # User model
│   │   ├── Contacto.java          # Contact model
│   │   └── Chat.java              # Chat model
│   ├── vistas/
│   │   ├── InterfazMensajeria.java # Main client GUI
│   │   └── InterfazVista.java     # View interface
│   ├── controlador/
│   │   └── Controlador.java       # MVC control logic
│   ├── cifrado/
│   │   ├── CifradoStrategy.java   # Strategy interface
│   │   ├── AesStrategy.java       # AES implementation
│   │   ├── DesStrategy.java       # DES implementation
│   │   └── TripleDesStrategy.java # 3DES implementation
│   ├── persistencia/
│   │   ├── MensajeDAO.java        # DAO interface
│   │   ├── MensajeDAOFactory.java # Abstract Factory
│   │   ├── XMLMensajeDAO.java     # XML persistence
│   │   ├── JSONMensajeDAO.java    # JSON persistence
│   │   └── TXTMensajeDAO.java     # TXT persistence
│   └── Observer.java              # Observer pattern
├── resources/
│   └── sonido.wav                 # Notification sound
├── data/                          # Persistence files
│   ├── usuario1.json
│   ├── usuario2.xml
│   └── ...
├── README.md
└── pom.xml (optional)
```

---

## 📊 Diagrams

### Sequence Diagram: Message Sending
```
Client A  →  Encryption  →  Primary Server  →  Monitor (replica)  →  Client B
    |            |                |                    |                  |
    |--encrypt--->|                |                    |                  |
    |            |--send---------->|                    |                  |
    |            |                |---replica state---->|                  |
    |            |                |--route-------------|----------------->|
    |            |                |                    |                  |--decrypt
    |            |                |                    |                  |--display
```

### Sequence Diagram: Failover
```
Monitor  →  Primary Server  →  Secondary Server
   |              |                     |
   |---ping------>|                     |
   |              X (down)              |
   |                                    |
   |---search new primary-------------->|
   |---synchronize state--------------->|
   |---assign PRIMARY role------------->|
   |                                    |
   |<--OK-------------------------------|
```

---

## 🤝 Contributing

Contributions are welcome. To contribute:

1. Fork the project
2. Create a branch for your feature (`git checkout -b feature/NewFeature`)
3. Commit your changes (`git commit -m 'Add new feature'`)
4. Push to the branch (`git push origin feature/NewFeature`)
5. Open a Pull Request

---

## 👥 Authors

See the repository commit history for contributors and individual changes.

---

## 🙏 Acknowledgments

- Inspired by distributed messaging systems like WhatsApp and Telegram
- Java Cryptography Architecture (JCA) documentation
- Gang of Four design patterns

---

## 📞 Contact

For questions or suggestions, contact: https://www.linkedin.com/in/saladinojc/

---

## Persistence examples

The repository includes synthetic sample conversations and contacts in the three supported formats:

- `DemoUser1.json` and `DemoUser1_contactos.json`
- `DemoUser2.xml` and `DemoUser2_contactos.xml`
- `DemoUser3.txt` and `DemoUser3_contactos.txt`

Names, messages, and timestamps are fictional. All sample network addresses use `127.0.0.1`. These files demonstrate the persistence formats; they do not configure or start client/server processes.
