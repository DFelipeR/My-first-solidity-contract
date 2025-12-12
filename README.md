# TasksContract - Smart Contract in Solidity

[🇪🇸 Español](#español) | [🇬🇧 English](#english)

---

## English

My first smart contract deployed using Truffle and Ganache.

### 📝 Description

A simple smart contract for decentralized task management. Allows creating tasks with title, description, and timestamp stored on-chain.

### 🛠️ Tech Stack

- **Solidity** ^0.8.6
- **Truffle** v5.11.5
- **Ganache** (local blockchain)
- **Node.js** v16.20.2

### 📦 Installation

```bash
# Install dependencies
npm install -g truffle

# Clone repository
git clone [your-repo-url]
cd myfirstcontract

# Start Ganache
# Download and start Ganache GUI or use ganache-cli
```

### 🚀 Usage

```bash
# Compile contracts
truffle compile

# Deploy to local network
truffle migrate

# Run Truffle console
truffle console
```

### 📋 Contract Structure

```solidity
struct Task {
    uint id;
    string title;
    string description;
    bool done;
    uint256 createdAt;
}
```

#### Main Functions

- `createTask(string _title, string _description)`: Creates a new task

### 📊 Gas Usage

- Deployment: ~476,704 gas
- createTask(): ~[to be measured]

### 🔜 Next Steps

- [ ] Implement `toggleDone()` function
- [ ] Add events for tracking
- [ ] Develop frontend with React + Web3.js
- [ ] Deploy to testnet (Sepolia/Goerli)

### 📄 License

MIT

---

## Español

Mi primer smart contract desplegado utilizando Truffle y Ganache.

### 📝 Descripción

Un contrato inteligente simple para gestión de tareas descentralizada. Permite crear tareas con título, descripción y timestamp almacenados on-chain.

### 🛠️ Tecnologías

- **Solidity** ^0.8.6
- **Truffle** v5.11.5
- **Ganache** (blockchain local)
- **Node.js** v16.20.2

### 📦 Instalación

```bash
# Instalar dependencias
npm install -g truffle

# Clonar el repositorio
git clone [tu-repo-url]
cd myfirstcontract

# Iniciar Ganache
# Descargar e iniciar Ganache GUI o usar ganache-cli
```

### 🚀 Uso

```bash
# Compilar contratos
truffle compile

# Desplegar en red local
truffle migrate

# Ejecutar en consola de Truffle
truffle console
```

### 📋 Estructura del Contrato

```solidity
struct Task {
    uint id;
    string title;
    string description;
    bool done;
    uint256 createdAt;
}
```

#### Funciones Principales

- `createTask(string _title, string _description)`: Crea una nueva tarea

### 📊 Gas Usado

- Deployment: ~476,704 gas
- createTask(): ~[por medir]

### 🔜 Próximos Pasos

- [ ] Implementar función `toggleDone()`
- [ ] Agregar eventos para tracking
- [ ] Desarrollar frontend con React + Web3.js
- [ ] Desplegar en testnet (Sepolia/Goerli)

### 📄 Licencia

MIT
