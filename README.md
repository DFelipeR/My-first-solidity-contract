# TasksContract - Smart Contract en Solidity

Mi primer smart contract desplegado utilizando Truffle y Ganache.

## 📝 Descripción

Un contrato inteligente simple para gestión de tareas descentralizada. Permite crear tareas con título, descripción y timestamp almacenados on-chain.

## 🛠️ Tecnologías

- **Solidity** ^0.8.6
- **Truffle** v5.11.5
- **Ganache** (blockchain local)
- **Node.js** v16.20.2

## 📦 Instalación

```bash
# Instalar dependencias
npm install -g truffle

# Clonar el repositorio
git clone [tu-repo-url]
cd myfirstcontract

# Iniciar Ganache
# Descargar e iniciar Ganache GUI o usar ganache-cli
```

## 🚀 Uso

```bash
# Compilar contratos
truffle compile

# Desplegar en red local
truffle migrate

# Ejecutar en consola de Truffle
truffle console
```

## 📋 Estructura del Contrato

```solidity
struct Task {
    uint id;
    string title;
    string description;
    bool done;
    uint256 createdAt;
}
```

### Funciones Principales

- `createTask(string _title, string _description)`: Crea una nueva tarea

## 📊 Gas Usado

- Deployment: ~476,704 gas
- createTask(): ~[por medir]

## 🔜 Próximos Pasos

- [ ] Implementar función `toggleDone()`
- [ ] Agregar eventos para tracking
- [ ] Desarrollar frontend con React + Web3.js
- [ ] Desplegar en testnet (Sepolia/Goerli)

## 📄 Licencia

MIT
