<div align="center">

<img src="docs/media/logo.webp" alt="The Nexus Battles VI" width="420" />

# 🎒 Nexus Battles VI — Player-Inventory

**Todo lo que un jugador posee: héroes, equipamiento, experiencia y cofres.**

<img src="https://img.shields.io/badge/NestJS-11-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS 11" />
<img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5.9" />
<img src="https://img.shields.io/badge/MongoDB-datos-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB datos" />
<img src="https://img.shields.io/badge/Pruebas-88%20archivos-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Pruebas 88 archivos" />
<img src="https://img.shields.io/badge/Licencia-MIT-F2C14E?style=for-the-badge" alt="Licencia MIT" />

<img src="docs/media/demo.gif" alt="Selección de héroe entre los ocho tipos y equipamiento de un Guerrero Tanque en Mi Inventario" width="800" />

[🎯 Qué hace](#-qué-hace) · [🧱 Arquitectura](#-arquitectura) · [⭐ Héroe](#-del-inventario-a-la-batalla) · [🔧 Cómo se hizo](#-cómo-se-hizo) · [🚀 Pruébalo](#-pruébalo-en-tu-equipo) · [🇺🇸 English](#-english)

</div>

---

## 🎯 Qué hace

Player-Inventory responde a dos preguntas: **qué tiene cada jugador** y **qué héroe lleva preparado**. Combat, Missions y Tournament le piden el héroe equipado; Commerce, Auction y los cofres le entregan objetos.

|                     |                                                                                                                  |
| ------------------- | ---------------------------------------------------------------------------------------------------------------- |
| 🧙 **Héroes**       | Ocho tipos: Guerrero Tanque y de Armas, Mago de Fuego y de Hielo, Pícaro de Veneno y de Machete, Chamán y Médico |
| 🛡️ **Equipamiento** | Hasta 2 armas, 6 piezas de armadura y 2 ítems por héroe                                                          |
| ⭐ **Progresión**   | Niveles del 1 al 8; las habilidades se desbloquean en los niveles 1, 3 y 5                                       |
| 🎁 **Entregas**     | Compras, cofres, objetos del rival, subastas y premios de torneo                                                 |
| 🔒 **Compromisos**  | Un objeto en subasta o un héroe en batalla no se puede tocar                                                     |
| 📦 **Capacidad**    | 200 espacios distintos; las unidades repetidas se apilan                                                         |

<table>
<tr>
<td align="center" width="50%"><img src="docs/media/inventario.webp" alt="Mi Inventario en tema oscuro" /><br /><sub>Mi Inventario</sub></td>
<td align="center" width="50%"><img src="docs/media/inventario-claro.webp" alt="Mi Inventario en tema claro" /><br /><sub>También en tema claro</sub></td>
</tr>
</table>

<sub>Las pantallas son de [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web), grabadas con datos de prueba.</sub>

## 🧱 Arquitectura

Clean + Hexagonal: el dominio no conoce NestJS ni la base de datos, y ESLint lo comprueba en cada PR.

```mermaid
flowchart LR
  web["🎮 Web"] -->|"HTTP + token"| entrada
  otros["⚔️ Combat · 🗺️ Missions<br/>🔨 Auction · 🛒 Commerce"] -->|"HTTP firmado (HMAC)"| entrada
  subgraph srv["🎒 Player-Inventory"]
    direction LR
    entrada["Adaptadores<br/>de entrada"] --> casos["Casos de uso"] --> dominio["Dominio<br/>inventario, héroe, nivel"]
    casos --> salida["Adaptadores<br/>de salida"]
  end
  salida --> base[("MongoDB")]
  salida -->|"qué es cada producto"| cat["📚 Catalog"]
```

- El inventario se guarda como **un solo documento**: o cambia entero o no cambia.
- Este servicio sabe **cuántos** tienes; Catalog sabe **qué son**. No duplica nombres ni precios.
- Cada entrega lleva un identificador de operación: repetirla **no da el objeto dos veces**.
- Pedir el inventario de otra persona responde «no existe», no «prohibido».

## ⭐ Del inventario a la batalla

```mermaid
flowchart LR
  a["Héroe<br/>y nivel"] --> d["Estadísticas<br/>efectivas"]
  b["Armas, armadura<br/>e ítems"] --> d
  c["Épica<br/>equipada"] --> d
  d --> e["⚔️ Combat<br/>empieza la batalla"]
  e --> f["🔒 Equipo<br/>bloqueado"]
  f --> g["Termina:<br/>experiencia y premios"]
```

| Nivel                  |  2  |  3  |  4  |  5  |  6  |  7   |  8   |
| ---------------------- | :-: | :-: | :-: | :-: | :-: | :--: | :--: |
| Experiencia para subir | 100 | 300 | 500 | 700 | 900 | 1100 | 1300 |

Mientras dura la batalla el equipamiento queda **congelado**: cambiar de espada a mitad de una pelea no sirve de nada.

## 🔧 Cómo se hizo

A cargo de **Team Alfa**. Nació como un inventario sencillo y terminó siendo el centro del juego: casi todos los demás servicios lo consultan o le entregan algo.

**Lo que se complicó**

- **La imagen no arrancaba en AWS.** Publicábamos solo para procesadores Intel y los servidores eran ARM. En la máquina de cada quien funcionaba; en la real, no. Desde entonces el CI publica para las dos.
- **Un identificador que no era UUID.** Al equipar, el servicio rechazaba identificadores válidos del catálogo. Y al revés, Combat enviaba uno legible donde aquí se exigía un UUID, y los cofres no llegaban. Un contrato se prueba con datos reales de los dos lados.
- **La consulta que podía cambiar de sentido.** El análisis de seguridad avisó de que un filtro de MongoDB construido con un objeto no falla: significa otra cosa. No era explotable, pero la validación se movió también junto a la consulta.

## 🚀 Pruébalo en tu equipo

Necesitas **Node.js 24**. Por defecto guarda en memoria, así que no hace falta Docker ni base de datos:

```bash
git clone https://github.com/Dabji/Nexus-Battle-Player-Inventory.git
cd Nexus-Battle-Player-Inventory
npm ci
npm run build
npm start
```

|                         |                                          |
| ----------------------- | ---------------------------------------- |
| Documentación de la API | <http://localhost:3002/api/docs>         |
| Estado del servicio     | <http://localhost:3002/api/health/ready> |

Arranca vacío: el inventario aparece cuando otro servicio entrega un producto. La experiencia completa se ve desde [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web).

<details>
<summary><b>🧪 Pruebas</b></summary>

```bash
npm run test:unit
npm run test:integration
npm run test:coverage   # falla por debajo del 80 %
npm run test:db         # MongoDB real con Testcontainers; requiere Docker
```

</details>

<details>
<summary><b>📁 Estructura</b></summary>

```text
src/
├── domain/          Inventario, equipamiento y progresión, sin dependencias
├── application/     Casos de uso y puertos
├── adapters/        HTTP, MongoDB y cliente de Catalog
└── infrastructure/  Configuración, migraciones, salud y arranque
```

</details>

## 📖 Documentación

- [Guía técnica](docs/guia-tecnica.md): contratos, configuración y detalle de cada historia
- [Arquitectura](docs/architecture.md) · [Héroe equipado](docs/equipped-hero-contract.md) · [Progresión](docs/hu-08-progresion.md) · [Poder](docs/hu-11-power.md)
- [Entregas de compra](docs/purchase-grants.md) · [Objetos en subasta](docs/auction-commitments.md) · [Premios de torneo](docs/tournament-prizes.md) · [Épicas](docs/hu-31-epic-effects.md)
- [🎓 Aprende con este repositorio](LEARN.md) · [Cómo contribuir](CONTRIBUTING.md) · [Seguridad](SECURITY.md) · [Cambios](CHANGELOG.md)

## 🧩 Parte de Nexus Battles VI

|     | Repositorio                                                            | Qué hace                                   | Datos / tecnología |
| --- | ---------------------------------------------------------------------- | ------------------------------------------ | ------------------ |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                       | La aplicación: todo lo que ve el jugador   | React              |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)               | Registro, sesión, roles y sanciones        | PostgreSQL         |
| 🎒  | **Player-Inventory** ← estás aquí                                      | Héroes, equipamiento, cofres e inventario  | MongoDB            |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)               | Productos, habilidades y su administración | MongoDB            |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)             | Carrito, pedidos y pago simulado           | PostgreSQL         |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                 | Batallas por turnos, chat e IA de combate  | MongoDB            |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)             | Misiones, dificultades y recompensas       | PostgreSQL         |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)         | Torneos de doble eliminación               | PostgreSQL         |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)               | Subastas, pujas y puja automática          | PostgreSQL         |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                 | Créditos, reservas y apuestas              | PostgreSQL         |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)           | Comentarios, reseñas y moderación          | PostgreSQL         |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)   | Avisos en la campana y correos             | MongoDB            |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)               | Asistente propio en Python, sin LLM        | PostgreSQL         |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure) | AWS con Terraform, ADR y despliegue        | Terraform          |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)         | Backlog, historias de usuario y Scrum      | GitHub Projects    |

## 👥 Quiénes lo construyeron

<table>
<tr>
<td align="center" width="140"><a href="https://github.com/Dabji"><img src="https://github.com/Dabji.png?size=120" width="64" alt="Dabji" /><br /><sub><b>Dabji</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/josemora090525"><img src="https://github.com/josemora090525.png?size=120" width="64" alt="josemora090525" /><br /><sub><b>josemora090525</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/StonksUp"><img src="https://github.com/StonksUp.png?size=120" width="64" alt="StonksUp" /><br /><sub><b>StonksUp</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/mateo181230-cmyk"><img src="https://github.com/mateo181230-cmyk.png?size=120" width="64" alt="mateo181230-cmyk" /><br /><sub><b>mateo181230-cmyk</b></sub></a><br /><sub>Team Beta</sub></td>
<td align="center" width="140"><a href="https://github.com/MEDINAX-JUAN"><img src="https://github.com/MEDINAX-JUAN.png?size=120" width="64" alt="MEDINAX-JUAN" /><br /><sub><b>MEDINAX-JUAN</b></sub></a><br /><sub>Team Beta</sub></td>
<td align="center" width="140"><a href="https://github.com/Richard117297"><img src="https://github.com/Richard117297.png?size=120" width="64" alt="Richard117297" /><br /><sub><b>Richard117297</b></sub></a><br /><sub>Team Alfa</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="https://github.com/Santiagovi2006"><img src="https://github.com/Santiagovi2006.png?size=120" width="64" alt="Santiagovi2006" /><br /><sub><b>Santiagovi2006</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/oscarsantoya"><img src="https://github.com/oscarsantoya.png?size=120" width="64" alt="oscarsantoya" /><br /><sub><b>oscarsantoya</b></sub></a><br /><sub>Team Gama</sub></td>
</tr>
</table>

<sub>Según el historial de este repositorio. El equipo completo, de 18 personas, está en [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web#-equipo).</sub>

## 📄 Licencia

Código bajo [licencia MIT](LICENSE). Proyecto académico de la Universidad Pontificia Bolivariana (UPB). El arte y la marca que aparecen en las capturas se rigen por el [inventario de recursos de Web](https://github.com/Dabji/Nexus-Battle-Web/blob/main/docs/assets/inventario-activos.md).

---

<div align="center">

## 🇺🇸 English

</div>

**Player-Inventory** owns everything a player has in Nexus Battles VI: heroes, gear, experience and rewards.

- **Eight hero types**, each with up to 2 weapons, 6 armor pieces and 2 items, and levels 1 to 8.
- **One atomic document per inventory:** it changes as a whole or not at all.
- **Idempotent grants:** repeating an operation never gives an item twice.
- **Commitments** lock items on auction and heroes in battle.
- **Clean + Hexagonal**, 88 test files and an 80% coverage floor.

**Run it:** `npm ci && npm run build && npm start` with Node.js 24. It stores data in memory by default; API docs at <http://localhost:3002/api/docs>.

<details>
<summary><b>All 15 repositories</b></summary>

|     | Repository                                                             | What it does                            | Data / tech     |
| --- | ---------------------------------------------------------------------- | --------------------------------------- | --------------- |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                       | The app: everything the player sees     | React           |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)               | Sign-up, sessions, roles and sanctions  | PostgreSQL      |
| 🎒  | **Player-Inventory** ← you are here                                    | Heroes, gear, chests and inventory      | MongoDB         |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)               | Products, skills and their back office  | MongoDB         |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)             | Cart, orders and simulated checkout     | PostgreSQL      |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                 | Turn-based battles, chat and combat AI  | MongoDB         |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)             | Missions, difficulties and rewards      | PostgreSQL      |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)         | Double-elimination tournaments          | PostgreSQL      |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)               | Auctions, bids and auto-bid             | PostgreSQL      |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                 | Credits, holds and stakes               | PostgreSQL      |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)           | Comments, reviews and moderation        | PostgreSQL      |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)   | In-app alerts and emails                | MongoDB         |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)               | In-house Python assistant, no LLM       | PostgreSQL      |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure) | AWS with Terraform, ADRs and deployment | Terraform       |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)         | Backlog, user stories and Scrum         | GitHub Projects |

</details>

Code under the [MIT License](LICENSE). Academic project of the Universidad Pontificia Bolivariana (UPB).
