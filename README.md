# ✈️ Flight Tracker — MuleSoft Integration

> 🇫🇷 Voir la version française ci-dessous | 🇬🇧 English version below

---

## 🇬🇧 English

Real-time flight integration between OpenSky Network API and Salesforce via MuleSoft.

### Architecture
OpenSky API → MuleSoft Scheduler → DataWeave → Salesforce Flight__c → REST API

### Stack
- MuleSoft 4.6 (Anypoint Studio)
- DataWeave 2.0
- RAML 1.0
- CloudHub 2.0

### Endpoints
- GET /api/flights → all flights
- GET /api/flights/today → today's flights only

### Features
- Auto sync every 30 min
- Error handling (429, 404, ANY)
- Salesforce External ID for idempotent upsert
- Deployed on CloudHub 2.0

### Setup
1. Configure config.yaml with your Salesforce credentials
2. Run locally with F5 in Anypoint Studio
3. Or deploy to CloudHub via Anypoint Platform

---

## 🇫🇷 Français

Intégration temps réel entre l'API OpenSky Network et Salesforce via MuleSoft.

### Architecture
OpenSky API → MuleSoft Scheduler → DataWeave → Salesforce Flight__c → API REST

### Stack
- MuleSoft 4.6 (Anypoint Studio)
- DataWeave 2.0
- RAML 1.0
- CloudHub 2.0

### Endpoints
- GET /api/flights → tous les vols
- GET /api/flights/today → vols du jour uniquement

### Fonctionnalités
- Sync automatique toutes les 30 min
- Gestion d'erreurs (429, 404, ANY)
- External ID Salesforce pour upsert idempotent
- Déployé sur CloudHub 2.0

### Installation
1. Configurer config.yaml avec vos credentials Salesforce
2. Lancer en local avec F5 dans Anypoint Studio
3. Ou déployer sur CloudHub via Anypoint Platform

## 📸 Screenshots

### MuleSoft Flow — Anypoint Studio
![MuleSoft Flow](screenshots/salesforce-flights-api.png) 📸 Screenshots

