# ADR-002: Estructura inicial del projecte (monorepo o repos separats)

## Context
El projecte és una aplicació **e-commerce de pàdel** amb:  
- **Front-end:** React (interfície d’usuari).  
- **Back-end:** Node.js + Express + MongoDB (API REST i lògica de negoci).  
- **Infraestructura:** Docker Compose per a desenvolupament i futurs desplegaments.  

Com que el projecte és **individual**, no hi ha problemàtiques de coordinació d’equip ni de gestió de múltiples fluxos de treball. Tot i així, cal escollir entre:  
1. **Monorepo**: un únic repositori amb front-end, back-end i infra.  
2. **Repos separats**: un repositori per cada component (frontend, backend, infra).  

---

## Opcions analitzades

### 🔹 Monorepo
Un únic repositori amb:  
- `/frontend` → codi React.  
- `/backend` → codi Node.js.  
- `/infra` → configuracions Docker, CI/CD i entorns.  

**Avantatges**  
- **Simplicitat màxima:** un sol repositori a gestionar.  
- Canvis de front i back junts, sense preocupar-se de sincronització.  
- Configuracions compartides (Docker, linting, scripts).  
- Més pràctic per un projecte d’autor únic i abast reduït.  

**Inconvenients**  
- Pot créixer ràpid i barrejar commits de front i back.  
- No permet separar fàcilment versions del front i del back si calgués.  

---

### 🔹 Repos separats
Un repositori per cada peça:
- `paddle-frontend`  
- `paddle-backend`  
- (opcional) `paddle-infra`  

**Avantatges**  
- Històric Git més net i modular.  
- Possible desplegament independent de front i back.  

**Inconvenients**  
- **Sobrecàrrega innecessària** per a un projecte individual.  
- Repetició de configuracions (Docker, linters).  
- Necessitat de sincronització manual entre repos.  

---

## Decisió
Es tria **Monorepo** com a estructura inicial del projecte.  

### Justificació
- El projecte és **individual** i no requereix coordinació amb altres desenvolupadors.  
- La simplicitat i la velocitat de desenvolupament són prioritàries.  
- El monorepo permet tenir **tot centralitzat**: codi, documentació, ADRs i configuració Docker.  
- És l’opció més eficient per a un projecte de curs i fàcilment defensable davant el professor.  
- Si en el futur l’aplicació creix, sempre es pot dividir en repos separats.  

---

## Conseqüències

### Positives
- **Un únic punt de gestió:** més fàcil de clonar, configurar i desplegar.  
- **Canvis coordinats:** el front i el back evolucionen junts.  
- **CI/CD i Docker unificats:** menys temps invertit en configuracions duplicades.  
- Perfecte per a un **projecte individual** d’àmbit acadèmic.  

### Negatives
- Historial Git amb commits barrejats de front i back.  
- Menys escalable si en un futur es vol separar en microserveis o equips grans.  

