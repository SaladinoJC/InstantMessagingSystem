# 📬 Sistema de Mensajería Instantánea Distribuido

[![Java](https://img.shields.io/badge/Java-17+-orange.svg)](https://www.oracle.com/java/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Sistema de mensajería instantánea distribuido con arquitectura cliente-servidor, que implementa **redundancia pasiva**, **persistencia de datos**, **cifrado de mensajes** y **monitoreo activo** para garantizar alta disponibilidad.

---

## 📑 Tabla de Contenidos

- [Características Principales](#-características-principales)
- [Arquitectura del Sistema](#️-arquitectura-del-sistema)
- [Patrones de Diseño Implementados](#-patrones-de-diseño-implementados)
- [Tecnologías y Algoritmos](#️-tecnologías-y-algoritmos)
- [Requisitos del Sistema](#-requisitos-del-sistema)
- [Instalación](#-instalación)
- [Configuración](#️-configuración)
- [Uso](#-uso)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Diagramas](#-diagramas)
- [Contribuciones](#-contribuciones)

---

## 🚀 Características Principales

### 💬 Mensajería
- **Chat en tiempo real** entre múltiples usuarios
- **Gestión de contactos** con nombres personalizados
- **Historial de conversaciones** persistente
- **Notificaciones visuales y sonoras** de mensajes nuevos
- **Interfaz gráfica moderna** con diseño oscuro

### 🔒 Seguridad
- **Cifrado de mensajes** con algoritmos:
  - AES (Advanced Encryption Standard)
  - DES (Data Encryption Standard)
  - Triple DES (3DES)
- Selección de algoritmo y clave personalizada por usuario

### 🔄 Alta Disponibilidad
- **Redundancia pasiva** con servidores primario y secundarios
- **Monitor activo** que supervisa el estado de los servidores
- **Failover automático** en caso de caída del servidor primario
- **Sincronización de estado** entre servidor primario y monitor
- **Replicación inmediata** de cambios de estado
- **Ping periódico** cada 2 segundos para detección de fallos

### 💾 Persistencia
- **Múltiples formatos** de almacenamiento:
  - XML
  - JSON
  - TXT (texto plano)
- **Factory Pattern** para gestión de DAOs
- **Guardado automático** de mensajes y contactos

### 🔌 Escalabilidad
- **Alta dinámica de servidores** en tiempo de ejecución
- **Asignación automática** de roles (primario/secundario)
- **Liberación automática** de recursos de servidores caídos

---

## 🏗️ Arquitectura del Sistema

### Componentes Principales
```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│   Cliente   │◄───────►│  Servidor   │◄───────►│   Monitor   │
│   (Swing)   │         │  Primario   │         │  (Control)  │
└─────────────┘         └─────────────┘         └─────────────┘
                              ▲ │                       │
                              │ │ Replicación           │ Ping
                              │ │ Estado                │ (2s)
                              │ ▼                       ▼
                        ┌─────────────┐         ┌─────────────┐
                        │  Servidor   │◄────────│  Servidor   │
                        │ Secundario  │         │ Secundario  │
                        └─────────────┘         └─────────────┘
```

### Flujo de Operaciones

#### 1. **Envío de Mensajes**
```
Cliente A → Cifrado → Servidor Primario → Replicación Monitor → Enrutamiento → Cliente B
```

#### 2. **Detección de Fallos**
```
Monitor → Ping (cada 2s) → Servidor Primario ❌
       → Selección nuevo primario
       → Sincronización de estado
       → Reasignación de roles
```

#### 3. **Alta de Servidor Dinámico**
```
Nuevo Servidor → Solicitud al Monitor (puerto 10003)
              → Asignación nombre y puerto
              → Rol SECUNDARIO
              → Registro exitoso
```

---

## 🎨 Patrones de Diseño Implementados

### 1. **Strategy Pattern** (Cifrado)
```java
CifradoStrategy
    ├── AesStrategy
    ├── DesStrategy
    └── TripleDesStrategy
```
Permite cambiar dinámicamente el algoritmo de cifrado sin modificar el código cliente.

### 2. **Abstract Factory Pattern** (Persistencia)
```java
MensajeDAOFactory
    ├── XMLFactory → XMLMensajeDAO
    ├── JSONFactory → JSONMensajeDAO
    └── TXTFactory → TXTMensajeDAO
```
Facilita la creación de familias de objetos relacionados (DAOs) sin especificar clases concretas.

### 3. **Observer Pattern** (Notificaciones)
```java
Observable (InterfazMensajeria)
    └── Observer (Controlador)
```
Notifica automáticamente cambios de estado (nuevos contactos) a los observadores registrados.

### 4. **MVC Pattern** (Arquitectura general)
- **Model**: Usuario, Mensaje, Contacto, Chat
- **View**: InterfazMensajeria, MonitorGUI
- **Controller**: Controlador

---

## 🛠️ Tecnologías y Algoritmos

### Cifrado
| Algoritmo | Tamaño de Clave | Seguridad |
|-----------|----------------|-----------|
| **AES** | 128/192/256 bits | Alta ⭐⭐⭐ |
| **DES** | 56 bits | Baja ⭐ (obsoleto) |
| **3DES** | 168 bits | Media ⭐⭐ |

### Comunicación
- **Sockets TCP/IP** para comunicación cliente-servidor
- **Serialización de objetos** Java para transferencia de datos
- **Multithreading** para manejo concurrente de conexiones

### Puertos del Sistema
| Servicio | Puerto | Descripción |
|----------|--------|-------------|
| Mensajes | 10000 | Envío/recepción de mensajes |
| Registros | 10001 | Registro y login de usuarios |
| Directorio | 10002 | Consulta de usuarios conectados |
| Altas Dinámicas | 10003 | Alta de nuevos servidores |
| Control S0 | 10004 | Control servidor 0 |
| Control S1 | 10005 | Control servidor 1 |
| Control S2-S9 | 10006-10013 | Control servidores 2-9 |
| Replicación | 10010 | Replicación estado al monitor |

---

## 📋 Requisitos del Sistema

### Software
- **Java JDK 17+** (recomendado 21)
- **IDE** (Eclipse, IntelliJ IDEA, NetBeans)
- **Maven** (opcional, si se usa gestión de dependencias)

### Hardware Mínimo
- **CPU**: Dual-core 2.0 GHz
- **RAM**: 2 GB
- **Disco**: 100 MB libres

---

## 📥 Instalación

### 1. Clonar el repositorio
```bash
git clone https://github.com/tu-usuario/sistema-mensajeria.git
cd sistema-mensajeria
```

### 2. Compilar el proyecto
```bash
# Con Maven
mvn clean compile

# O manualmente con javac
javac -d bin src/**/*.java
```

### 3. Configurar recursos
Asegúrate de tener el archivo `sonido.wav` en la carpeta `resources/` para las notificaciones.

---

## ⚙️ Configuración

### Configuración del Monitor
```java
// En la clase Main o script de inicio
List<Integer> puertosControl = Arrays.asList(10004, 10005, 10006);
Monitor monitor = new Monitor(puertosControl);
```

### Configuración de Servidores
```java
// Servidor inicial (se asignará como primario)
Servidor servidor1 = new Servidor("S0", 10004);

// Servidores secundarios
Servidor servidor2 = new Servidor("S1", 10005);
Servidor servidor3 = new Servidor("S2", 10006);
```

### Configuración de Cliente
```java
// Parámetros de usuario
String nickname = "usuario1";
String algoritmo = "AES"; // "AES", "DES", o "Triple DES"
String clave = "miClaveSecreta123";
int tipoAlmacenamiento = 2; // 1=XML, 2=JSON, 3=TXT

Usuario usuario = new Usuario(nickname, ip, puerto, tipoAlmacenamiento);
InterfazMensajeria interfaz = new InterfazMensajeria(usuario, algoritmo, clave);
```

---

## 🎮 Uso

### Iniciar el Sistema

#### 1. **Iniciar el Monitor**
```java
public static void main(String[] args) {
    List<Integer> puertos = Arrays.asList(10004, 10005, 10006);
    Monitor monitor = new Monitor(puertos);
}
```

#### 2. **Iniciar Servidores**
```java
// Terminal 1
Servidor s1 = new Servidor("S0", 10004);

// Terminal 2
Servidor s2 = new Servidor("S1", 10005);

// Terminal 3
Servidor s3 = new Servidor("S2", 10006);
```

El monitor asignará automáticamente a **S0** como primario y el resto como secundarios.

#### 3. **Iniciar Clientes**
```java
Usuario usuario = new Usuario("Alice", "localhost", 5001, 2);
InterfazMensajeria interfaz = new InterfazMensajeria(usuario, "AES", "clave123");
```

### Funcionalidades del Cliente

#### **Agregar Contactos**
1. Clic en "Agregar Contacto"
2. Seleccionar usuario del directorio
3. Asignar nombre personalizado
4. ¡Listo para chatear!

#### **Enviar Mensajes**
1. Seleccionar contacto de la lista
2. Escribir mensaje en el área de texto
3. Presionar Enter o "Enviar"
4. El mensaje se cifra automáticamente antes de enviarse

#### **Notificaciones**
- Los contactos con mensajes nuevos aparecen marcados como **(nuevo)**
- Se reproduce un sonido al recibir mensajes
- Los mensajes no leídos se conservan marcados hasta abrir el chat

### Gestión de Servidores

#### **Alta Dinámica de Servidor**
```java
// El nuevo servidor solicita nombre y puerto al monitor
Socket s = new Socket("localhost", 10003);
ObjectOutputStream out = new ObjectOutputStream(s.getOutputStream());
ObjectInputStream in = new ObjectInputStream(s.getInputStream());

out.writeObject("CONSULTA_LIBRES");
List<String> nombresLibres = (List<String>) in.readObject();
List<Integer> puertosLibres = (List<Integer>) in.readObject();

// Solicitar alta con nombre y puerto disponibles
out.writeObject("ALTA_SERVIDOR");
out.writeObject(nombresLibres.get(0)); // ej: "S3"
out.writeObject(puertosLibres.get(0));  // ej: 10007
```

#### **Simulación de Fallo**
Simplemente cierra la ventana del servidor primario. El monitor detectará la caída en 2 segundos y promoverá automáticamente un secundario.

---

## 📁 Estructura del Proyecto
```
sistema-mensajeria/
├── src/
│   ├── servidor/
│   │   ├── Monitor.java           # Supervisión y failover
│   │   └── Servidor.java          # Lógica servidor primario/secundario
│   ├── mensajeria/
│   │   ├── Mensaje.java           # Modelo de mensaje
│   │   ├── Usuario.java           # Modelo de usuario
│   │   ├── Contacto.java          # Modelo de contacto
│   │   └── Chat.java              # Modelo de chat
│   ├── vistas/
│   │   ├── InterfazMensajeria.java # GUI principal cliente
│   │   └── InterfazVista.java     # Interfaz para vistas
│   ├── controlador/
│   │   └── Controlador.java       # Lógica de control MVC
│   ├── cifrado/
│   │   ├── CifradoStrategy.java   # Interfaz Strategy
│   │   ├── AesStrategy.java       # Implementación AES
│   │   ├── DesStrategy.java       # Implementación DES
│   │   └── TripleDesStrategy.java # Implementación 3DES
│   ├── persistencia/
│   │   ├── MensajeDAO.java        # Interfaz DAO
│   │   ├── MensajeDAOFactory.java # Abstract Factory
│   │   ├── XMLMensajeDAO.java     # Persistencia XML
│   │   ├── JSONMensajeDAO.java    # Persistencia JSON
│   │   └── TXTMensajeDAO.java     # Persistencia TXT
│   └── Observer.java              # Patrón Observer
├── resources/
│   └── sonido.wav                 # Sonido notificación
├── data/                          # Archivos de persistencia
│   ├── usuario1.json
│   ├── usuario2.xml
│   └── ...
├── README.md
└── pom.xml (opcional)
```

---

## 📊 Diagramas

### Diagrama de Secuencia: Envío de Mensaje
```
Cliente A  →  Cifrado  →  Servidor Primario  →  Monitor (réplica)  →  Cliente B
    |            |              |                      |                  |
    |--cifrar--->|              |                      |                  |
    |            |--enviar----->|                      |                  |
    |            |              |---replica estado---->|                  |
    |            |              |--enrutar-------------|----------------->|
    |            |              |                      |                  |--descifrar
    |            |              |                      |                  |--mostrar
```

### Diagrama de Secuencia: Failover
```
Monitor  →  Servidor Primario  →  Servidor Secundario
   |              |                       |
   |---ping------>|                       |
   |              X (caído)               |
   |                                      |
   |---buscar nuevo primario------------->|
   |---sincronizar estado---------------->|
   |---asignar rol PRIMARIO--------------->|
   |                                      |
   |<--OK----------------------------------|
```

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para contribuir:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/NuevaCaracteristica`)
3. Commit tus cambios (`git commit -m 'Añade nueva característica'`)
4. Push a la rama (`git push origin feature/NuevaCaracteristica`)
5. Abre un Pull Request

---

## 📝 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

---

## 👥 Autores

- **Tu Nombre** - *Desarrollo inicial* - [tu-usuario](https://github.com/tu-usuario)

---

## 🙏 Agradecimientos

- Inspirado en sistemas de mensajería distribuidos como WhatsApp y Telegram
- Documentación de Java Cryptography Architecture (JCA)
- Patrones de diseño de Gang of Four

---

## 📞 Contacto

Para preguntas o sugerencias, contacta a: tu-email@ejemplo.com

---

<p align="center">
  Hecho con ❤️ para la comunidad de desarrollo
</p>
