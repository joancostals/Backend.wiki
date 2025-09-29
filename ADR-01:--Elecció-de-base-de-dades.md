# ADR-001: Elecció de base de dades

## Context
El projecte és el desenvolupament d’una aplicació **e-commerce** centrada en la venda de **pales de pàdel i material esportiu relacionat** (boles, motxilles, sabatilles, roba tècnica i accessoris).  

Les necessitats del domini són:

- **Productes esportius variats**, amb atributs diferents segons la categoria:  
  - Pales: material, pes, forma, nivell de jugador, balanç.  
  - Sabatilles: talles, color, ús (indoor/outdoor).  
  - Accessoris: tipologia (grip, protectors, boles).  
- **Gestió d’usuaris** (clients i administradors), amb informació d’enviament i historial de comandes.  
- **Comandes** que han de conservar el preu i característiques del producte en el moment de la compra (*snapshot*).  
- **Inventari** que decreix en temps real quan un client compra un producte.  
- **Reviews i valoracions** dels productes.  
- **Carrets temporals**, amb caducitat si no es finalitza la compra.  

Els requeriments tècnics són:
- **Flexibilitat d’esquema** per adaptar-nos a productes amb atributs diferents.  
- **Escalabilitat** (creixement previst del catàleg i dels usuaris).  
- **Integració amb Node.js** via drivers oficials o ODM (Mongoose).  
- **Suport de text search** per a consultes com: *“pala control carbon”*.  

---

## Decisió
Es farà servir **MongoDB** com a base de dades principal.  
- En **desenvolupament local**, MongoDB s’executarà amb **Docker Compose** (contenidor únic).  
- En **producció**, el desplegament serà en un **Replica Set** (3 nodes) amb:  
  - Autenticació via SCRAM-SHA-256.  
  - TLS activat per connexions segures.  
  - Backups programats (incrementals i complets).  
- L’accés des de l’aplicació es farà amb un **usuari específic amb permisos mínims**, configurat mitjançant variables d’entorn `.env` (mai al repositori).  

---

## Conseqüències

### Positives
- **Esquema flexible**: permet adaptar productes segons la categoria (pales, sabatilles, boles, accessoris).  
- **Documents auto-continguts**: una comanda inclou directament els productes i preus en el moment de compra.  
- **Integració fluida** amb Node.js i Mongoose.  
- **Escalabilitat** amb rèpliques i sharding si creix el volum de dades.  
- **Indexació i text search** ideals per cerques de productes.  

### Negatives
- **Relacions complexes** (p. ex. creuaments de productes i categories) no són tan naturals com en SQL.  
- **Consistència eventual**: cal definir snapshots a comandes per evitar incoherències de preus.  
- **Transaccions multi-document** tenen cost de rendiment i només funcionen en replica sets.  
- **Migració futura** a SQL pot ser costosa si es requereix integritat relacional estricta.  

---

## Col·leccions previstes
- `users` → clients i administradors.  
- `products` → catàleg de productes (pales, sabatilles, accessoris).  
- `categories` → classificació (pales control, potència, híbrides; roba, calçat).  
- `orders` → comandes amb snapshot de preus.  
- `carts` → carrets temporals (TTL).  
- `reviews` → valoracions i comentaris.  
- `payments` → registres de transaccions.  

---

## Patrons de modelatge
- **Embed**: adreces dins de l’usuari; línies de producte dins de la comanda.  
- **Reference**: producte dins de review; categories amb múltiples productes.  
- **Snapshot**: guardar a l’ordre la informació del producte (nom, variant, preu) per evitar inconsistències futures.  

---

## Alternatives descartades
- **PostgreSQL**: molt potent en integritat i consultes, però rígid per atributs variables (pales vs sabatilles).  
- **Firestore**: fàcil d’escalar, però limitacions en consultes complexes i fort *vendor lock-in*.  
- **DynamoDB / Cassandra**: escalen bé, però massa complexos i no aporten beneficis clars al nostre cas.  

---


