# 🃏 CardsApiDemoApp

[![Node.js](https://img.shields.io/badge/Node.js-v22.19.0-green.svg)](https://nodejs.org/)  
[![Status](https://img.shields.io/badge/status-demo-orange.svg)](#)

A **Node.js demo server** showcasing APIs for a **card system management application**.  
This project simulates basic card operations such as **transaction checks, authorization, and balance inquiries**.

---

## 📑 Table of Contents
- [Getting Started](#getting-started)  
- [Project Files](#project-files)  
- [API Endpoints](#api-endpoints)  
- [Example Console Output](#example-console-output)  
- [Notes](#notes)  
- [Customer JSON Schema](#customer-json-schema)  
- [Development Steps](#development-steps)  

---

## Getting Started

### 1. Prerequisites
- [Node.js](https://nodejs.org/) (v22 or later recommended)  
- [Postman](https://www.postman.com/) (optional, for API testing)

### 2. Installation
Clone or download the project and navigate to the project directory:

```bash
cd C:\0Projects\cardApis
```

Start the server:
```bash
node serverEri.js
```

⚠️ Replace `C:\0Projects\cardApis` with the directory where you installed the project.  
Run the command prompt (CMD) in **Administrator mode** for best results.

---

## Project Files

- **`serverEri.js`** → Main server file with Greek comments explaining the logic.  
  - On **line 8**, it parses a local JSON file with dummy data.  
  - UTF-8 encoding is enabled (Greek characters supported).  

- **`pelates.json`** → Contains 5 dummy customer records for testing.  

---

## API Endpoints

### 1. **Check Customer by AFM**
```http
GET /elegxosIparxisPelatiAFM?afm=123456789
```
- ✅ Returns customer if AFM exists  
- ❌ Returns nothing if AFM not found (`999999999`, `987654321`)

---

### 2. **Check Transaction Status**
```http
GET /elegxosStatusSinallagis?id_sinallagis=TXN-20250917-001
```
- Valid ID → Returns status  
- Invalid ID (`ABC123`) → Not found  

---

### 3. **API Online Check**
```http
GET /elegxosApiOnline
```
- No input required  
- Returns execution timestamp (useful for multiple calls)

---

### 4. **Check Problem Codes**
```http
GET /elegxosProvlimatwnCodeStatus?id_sinallagis=TXN-20250917-002
```
- Example return values:  
  - `01` → CVV Issue  
  - `02` → Expired Card  

---

### 5. **Authorization Simulation**
```http
GET /AuthorizationSimulation?afm=123456789&poso=50&EidosSinallagis=01
```
- Approved if amount ≤ 1000  
- Declined if amount > 1000  
- Returns error if customer does not exist  

---

### 6. **Balance Inquiry**
```http
GET /BalanceInquiry?afm=123456789
```
- Returns balance if customer exists  
- No result if AFM not found  

---

### 7. **General Monitoring Dashboard**
```http
GET /GeneralMonitoring
```
- Returns overall health check of all APIs  
- Useful for **UAT/Production migration** monitoring  
- Example output: summary of all services with `status: OK`

---

## Example Console Output

When the server starts correctly, you should see:  
```
Server running on http://localhost:3000
```
<img width="975" height="534" alt="image" src="https://github.com/user-attachments/assets/8708d575-c5f7-42a5-be23-783aeebe81da" />

---

## Notes
- This project is intended for **demo purposes only**.  
- Greek comments are included in the code for easier understanding.  
- UTF-8 encoding ensures Greek characters are supported.  

---

## Customer JSON Schema

Example structure of a customer record used in the APIs:

```json
{
  "afm": "string",                  
  "id_sinallagis": "string",        
  "codeStatusProvlimata": "string", 
  "StatusSinallagis": "string",     
  "onoma": "string",                
  "epitheto": "string",             
  "EidosKartas": "string",          
  "EidosSinallagis": "string",      
  "Timestamp": "string",            
  "DescriptionAndComments": "string",
  "ArithmosKartos": "string",       
  "ExpiryDate": "string",           
  "BankCode": "string",             
  "CustomerSegment": "string",      
  "Country": "string"               
}
```

---

## Development Steps

1. Installed Postman and tested a dummy endpoint:  
   ```http
   https://jsonplaceholder.typicode.com/todos/1
   ```
2. Installed **Node.js v22.19.0 (64-bit)**  
   - Created folder: `C:\0Projects\cardApis`  
   - Installed dependencies (`express` server for localhost)  
3. Started the server and verified console logs.  
4. Successfully tested APIs via Postman/Chrome.  

---
