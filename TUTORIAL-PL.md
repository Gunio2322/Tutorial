# 🏭 Kompletny Poradnik: Zdalne Sterowanie PLC przez Dashboard Web

## 📚 Spis Treści
1. [Wprowadzenie](#wprowadzenie)
2. [Wymagania](#wymagania)
3. [Część 1: Program dla Sterownika (PLC)](#część-1-program-dla-sterownika-plc)
4. [Część 2: Backend (Node.js + Express)](#część-2-backend-nodejs--express)
5. [Część 3: Frontend (React Dashboard)](#część-3-frontend-react-dashboard)
6. [Część 4: Konfiguracja i Uruchomienie](#część-4-konfiguracja-i-uruchomienie)
7. [Część 5: Testowanie](#część-5-testowanie)
8. [Rozwiązywanie Problemów](#rozwiązywanie-problemów)

---

## Wprowadzenie

Ten poradnik pokaże Ci **krok po kroku** jak stworzyć system zdalnego sterowania sterownikiem PLC Mitsubishi FX5U przez przeglądarkę internetową.

### Co będziemy robić?

**Prosty przykład:**
- 🔴 **Przycisk ON** na dashboardzie → Włącza **Y0** (wyjście) → Zapala lampkę/uruchamia urządzenie
- 🟢 **Przycisk OFF** na dashboardzie → Wyłącza **Y0** → Gasi lampkę/zatrzymuje urządzenie
- 👁️ **Wskaźnik X0** na dashboardzie → Pokazuje stan **X0** (wejście) → Np. czy urządzenie rzeczywiście działa

### Jak to działa?

```
┌─────────────┐       Modbus TCP/IP        ┌──────────┐
│  Dashboard  │ ←─────────────────────────→ │   PLC    │
│   (React)   │      (port 502)            │  FX5U    │
└─────────────┘                            └──────────┘
       ↕                                          ↕
   WebSocket                               Y0 → Lampka
       ↕                                    X0 ← Przycisk
┌─────────────┐
│   Backend   │
│  (Node.js)  │
└─────────────┘
```

---

## Wymagania

### Hardware:
- ✅ Sterownik **Mitsubishi FX5U** (lub podobny z Modbus TCP)
- ✅ Kabel Ethernet (połączenie PLC ↔ komputer)
- ✅ Lampka podłączona do **Y0** (wyjście)
- ✅ Przycisk/czujnik podłączony do **X0** (wejście) - opcjonalnie

### Software:
- ✅ **GX Works3** (do programowania PLC)
- ✅ **Node.js** v16+ (https://nodejs.org)
- ✅ **Visual Studio Code** (opcjonalnie, do edycji kodu)
- ✅ Przeglądarka (Chrome, Firefox, Edge)

### Wiedza:
- 🟢 Podstawy PLC (wejścia/wyjścia)
- 🟢 Podstawy JavaScript (nie musisz być ekspertem!)
- 🟢 Umiejętność obsługi GX Works3

---

## Część 1: Program dla Sterownika (PLC)

### 1.1 Prosty Program w Ladder (LD)

Stworzymy najprostszy program - przepisujący stan z Modbus na wyjścia.

**Otwórz GX Works3:**

1. Stwórz nowy projekt: **File → New Project**
2. Wybierz: **FX5U** (lub Twój model)
3. Otwórz **MAIN → ProgramBody**

**Wpisz program w Ladder:**

```
Szczebel 0 - Sterowanie Y0 z Modbus (M10)
|---[ M10 ]---( Y0 )---|

Szczebel 1 - Odczyt X0 do pamięci (opcjonalnie)
|---[ X0 ]---( M0 )---|

Szczebel 2 - END
|---[END]---|
```

**Co to robi?**
- **M10** - bit pamięci, który Dashboard będzie ustawiał przez Modbus
- **Y0** - fizyczne wyjście, które włącza/wyłącza lampkę
- **X0** - fizyczne wejście, odczytywane przez Dashboard
- **M0** - bit pamięci przechowujący stan X0 (dla Modbus)

### 1.2 Alternatywnie: Program w ST (Structured Text)

Jeśli wolisz ST, stwórz **Function Block**:

**FB/FUN → Add New Data → Name: FB_Simple → Type: ST**

```st
FUNCTION_BLOCK FB_Simple

VAR_INPUT
END_VAR

VAR_OUTPUT
END_VAR

VAR
END_VAR

(* Sterowanie Y0 z Modbus M10 *)
Y0 := M10;

(* Odczyt X0 do pamieci M0 *)
M0 := X0;

END_FUNCTION_BLOCK
```

**Wywołaj w MAIN (ProgramBody):**

```st
VAR
    fbSimple : FB_Simple;
END_VAR

fbSimple();
```

### 1.3 Konfiguracja Modbus TCP w PLC

**Krok 1: Włącz Ethernet**
```
Parameter → Module Parameter → Built-in Ethernet Port
```

**Krok 2: Ustaw IP sterownika**
```
IP Address: 192.168.1.100
Subnet Mask: 255.255.255.0
Gateway: 192.168.1.1
```

**Krok 3: Włącz Modbus/TCP**
```
Communication Protocol: Modbus/TCP
Port Number: 502
Unit ID: 1
```

**Krok 4: Zapisz i wgraj do PLC**
```
1. Build → Rebuild All
2. Online → Write to PLC
3. Remote Operation → RUN
```

### 1.4 Mapowanie Adresów Modbus

**Ważne dla Mitsubishi FX5U:**

| Urządzenie PLC | Typ Modbus | Adres Modbus | Funkcja Modbus |
|----------------|------------|--------------|----------------|
| **Y0** (wyjście) | Coil | 1280 (0x0500) | FC05 Write Single Coil |
| **X0** (wejście) | Discrete Input | 1024 (0x0400) | FC02 Read Discrete Inputs |
| **M0** (pamięć) | Coil | 2048 (0x0800) | FC01 Read Coils |
| **M10** (pamięć) | Coil | 2058 (0x080A) | FC05 Write Single Coil |

**Zapamiętaj te adresy - będą potrzebne w kodzie Node.js!**

---

## Część 2: Backend (Node.js + Express)

### 2.1 Struktura Projektu

Stwórz folder projektu:

```bash
mkdir plc-dashboard
cd plc-dashboard
```

### 2.2 Inicjalizacja Node.js

```bash
npm init -y
```

### 2.3 Instalacja Zależności

```bash
npm install express cors dotenv modbus-serial ws
```

**Co instalujemy?**
- `express` - serwer HTTP dla API
- `cors` - pozwala na komunikację frontend ↔ backend
- `dotenv` - zarządzanie konfiguracją (IP PLC, itp.)
- `modbus-serial` - biblioteka Modbus TCP
- `ws` - WebSocket (real-time updates)

### 2.4 Plik Konfiguracyjny (.env)

Stwórz plik `.env`:

```env
PLC_HOST=192.168.1.100
PLC_PORT=502
PLC_UNIT_ID=1
PORT=3001
```

### 2.5 Kod Serwera (server.js)

Stwórz plik `server.js`:

```javascript
import express from 'express';
import http from 'http';
import { WebSocketServer } from 'ws';
import cors from 'cors';
import dotenv from 'dotenv';
import ModbusRTU from 'modbus-serial';

dotenv.config();

const app = express();
const server = http.createServer(app);
const wss = new WebSocketServer({ server });

app.use(cors());
app.use(express.json());

// ============================================================================
// KONFIGURACJA PLC
// ============================================================================

let modbusClient = null;
let connected = false;

// Stan urządzenia
const deviceState = {
  y0: false,   // Stan wyjścia Y0
  x0: false,   // Stan wejścia X0
  timestamp: new Date().toISOString()
};

// Adresy Modbus dla Mitsubishi FX5U
const ADDRESSES = {
  Y0: 1280,    // 0x0500 - Wyjście Y0
  X0: 1024,    // 0x0400 - Wejście X0
  M0: 2048,    // 0x0800 - Pamięć M0
  M10: 2058    // 0x080A - Pamięć M10 (do sterowania Y0)
};

const config = {
  host: process.env.PLC_HOST || '192.168.1.100',
  port: parseInt(process.env.PLC_PORT) || 502,
  unitId: parseInt(process.env.PLC_UNIT_ID) || 1,
  timeout: 3000
};

// ============================================================================
// POŁĄCZENIE Z PLC
// ============================================================================

const connectPLC = async () => {
  try {
    console.log(`🔌 Łączenie z PLC: ${config.host}:${config.port}`);
    
    modbusClient = new ModbusRTU();
    await modbusClient.connectTCP(config.host, { port: config.port });
    modbusClient.setID(config.unitId);
    modbusClient.setTimeout(config.timeout);
    
    connected = true;
    console.log('✅ Połączono z PLC');
    
    // Uruchom cykliczny odczyt
    startCyclicRead();
    
  } catch (error) {
    console.error('❌ Błąd połączenia z PLC:', error.message);
    connected = false;
    
    // Ponów próbę za 5 sekund
    setTimeout(connectPLC, 5000);
  }
};

// ============================================================================
// ODCZYT STANU X0 (wejście)
// ============================================================================

const readX0 = async () => {
  try {
    if (!connected || !modbusClient) return;
    
    // Odczyt wejścia X0 (adres 1024)
    const result = await modbusClient.readDiscreteInputs(ADDRESSES.X0, 1);
    deviceState.x0 = result.data[0];
    deviceState.timestamp = new Date().toISOString();
    
    console.log(`📥 X0 = ${deviceState.x0 ? 'HIGH' : 'LOW'}`);
    
  } catch (error) {
    console.error('❌ Błąd odczytu X0:', error.message);
  }
};

// ============================================================================
// ZAPIS STANU Y0 (wyjście)
// ============================================================================

const writeY0 = async (state) => {
  try {
    if (!connected || !modbusClient) {
      throw new Error('PLC nie połączony');
    }
    
    // Zapis do wyjścia Y0 (adres 1280)
    await modbusClient.writeCoil(ADDRESSES.Y0, state);
    deviceState.y0 = state;
    
    console.log(`✅ Y0 = ${state ? 'ON' : 'OFF'}`);
    
    return { success: true, y0: state };
    
  } catch (error) {
    console.error('❌ Błąd zapisu Y0:', error.message);
    throw error;
  }
};

// ============================================================================
// CYKLICZNY ODCZYT (co 500ms)
// ============================================================================

const startCyclicRead = () => {
  setInterval(async () => {
    if (connected) {
      await readX0();
      // Rozgłoś stan przez WebSocket
      broadcastState();
    }
  }, 500);
};

// ============================================================================
// WEBSOCKET - REAL-TIME UPDATES
// ============================================================================

wss.on('connection', (ws) => {
  console.log('🔌 Klient podłączony');
  
  // Wyślij początkowy stan
  ws.send(JSON.stringify({
    type: 'init',
    data: deviceState,
    connected: connected
  }));
  
  ws.on('close', () => {
    console.log('🔌 Klient rozłączony');
  });
});

// Rozgłoś stan do wszystkich klientów
const broadcastState = () => {
  wss.clients.forEach((client) => {
    if (client.readyState === 1) { // OPEN
      client.send(JSON.stringify({
        type: 'update',
        data: deviceState,
        connected: connected
      }));
    }
  });
};

// ============================================================================
// REST API ENDPOINTS
// ============================================================================

// Odczyt stanu
app.get('/api/state', (req, res) => {
  res.json({
    success: true,
    connected: connected,
    data: deviceState
  });
});

// Włącz Y0 (ON)
app.post('/api/y0/on', async (req, res) => {
  try {
    await writeY0(true);
    res.json({
      success: true,
      message: 'Y0 włączony',
      data: deviceState
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      error: error.message
    });
  }
});

// Wyłącz Y0 (OFF)
app.post('/api/y0/off', async (req, res) => {
  try {
    await writeY0(false);
    res.json({
      success: true,
      message: 'Y0 wyłączony',
      data: deviceState
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      error: error.message
    });
  }
});

// Health check
app.get('/api/health', (req, res) => {
  res.json({
    status: connected ? 'OK' : 'PLC_OFFLINE',
    plc: {
      connected: connected,
      host: config.host,
      port: config.port
    },
    uptime: process.uptime()
  });
});

// ============================================================================
// START SERWERA
// ============================================================================

const PORT = process.env.PORT || 3001;

server.listen(PORT, () => {
  console.log(`
╔═══════════════════════════════════════════╗
║  🏭 PLC Dashboard Backend                ║
╠═══════════════════════════════════════════╣
║  Server: http://localhost:${PORT}           ║
║  PLC: ${config.host}:${config.port}                    ║
║                                           ║
║  Endpointy:                               ║
║  • GET  /api/state       - odczyt stanu  ║
║  • POST /api/y0/on       - włącz Y0      ║
║  • POST /api/y0/off      - wyłącz Y0     ║
║  • GET  /api/health      - status        ║
╚═══════════════════════════════════════════╝
  `);
  
  // Połącz z PLC
  connectPLC();
});
```

### 2.6 Uruchomienie Backendu

W `package.json` dodaj:

```json
{
  "type": "module",
  "scripts": {
    "start": "node server.js"
  }
}
```

Uruchom:

```bash
npm start
```

Powinieneś zobaczyć:
```
🔌 Łączenie z PLC: 192.168.1.100:502
✅ Połączono z PLC
🏭 PLC Dashboard Backend
Server: http://localhost:3001
```

---

## Część 3: Frontend (React Dashboard)

### 3.1 Stwórz Aplikację React

```bash
npx create-react-app client
cd client
```

### 3.2 Instalacja Zależności

```bash
npm install
```

### 3.3 Kod Dashboardu (src/App.js)

Zastąp zawartość `src/App.js`:

```javascript
import React, { useState, useEffect } from 'react';
import './App.css';

function App() {
  const [state, setState] = useState({
    y0: false,
    x0: false,
    connected: false
  });
  
  const [loading, setLoading] = useState(false);
  const ws = React.useRef(null);

  // ========================================================================
  // POŁĄCZENIE WEBSOCKET
  // ========================================================================
  
  useEffect(() => {
    // Połącz z backendem (WebSocket)
    const wsUrl = 'ws://localhost:3001';
    ws.current = new WebSocket(wsUrl);

    ws.current.onopen = () => {
      console.log('✅ WebSocket połączony');
    };

    ws.current.onmessage = (event) => {
      const message = JSON.parse(event.data);
      
      if (message.type === 'init' || message.type === 'update') {
        setState({
          y0: message.data.y0,
          x0: message.data.x0,
          connected: message.connected
        });
      }
    };

    ws.current.onclose = () => {
      console.log('❌ WebSocket rozłączony');
      setState(prev => ({ ...prev, connected: false }));
    };

    return () => {
      if (ws.current) {
        ws.current.close();
      }
    };
  }, []);

  // ========================================================================
  // STEROWANIE Y0
  // ========================================================================

  const handleY0On = async () => {
    setLoading(true);
    try {
      const response = await fetch('http://localhost:3001/api/y0/on', {
        method: 'POST'
      });
      const data = await response.json();
      console.log('✅ Y0 włączony:', data);
    } catch (error) {
      console.error('❌ Błąd:', error);
      alert('Błąd komunikacji z serwerem!');
    } finally {
      setLoading(false);
    }
  };

  const handleY0Off = async () => {
    setLoading(true);
    try {
      const response = await fetch('http://localhost:3001/api/y0/off', {
        method: 'POST'
      });
      const data = await response.json();
      console.log('✅ Y0 wyłączony:', data);
    } catch (error) {
      console.error('❌ Błąd:', error);
      alert('Błąd komunikacji z serwerem!');
    } finally {
      setLoading(false);
    }
  };

  // ========================================================================
  // INTERFEJS
  // ========================================================================

  return (
    <div className="App">
      <header className="App-header">
        <h1>🏭 PLC Dashboard</h1>
        
        {/* Status połączenia */}
        <div className={`connection-status ${state.connected ? 'connected' : 'disconnected'}`}>
          {state.connected ? '🟢 PLC Połączony' : '🔴 PLC Rozłączony'}
        </div>

        {/* Stan wejścia X0 */}
        <div className="input-status">
          <h2>📥 Wejście X0</h2>
          <div className={`indicator ${state.x0 ? 'active' : 'inactive'}`}>
            {state.x0 ? '🟢 HIGH' : '⚫ LOW'}
          </div>
          <p>Stan: {state.x0 ? 'WŁĄCZONE' : 'WYŁĄCZONE'}</p>
        </div>

        {/* Sterowanie wyjściem Y0 */}
        <div className="output-control">
          <h2>📤 Wyjście Y0 (Lampka/Urządzenie)</h2>
          <div className={`indicator ${state.y0 ? 'active' : 'inactive'}`}>
            {state.y0 ? '🔴 ON' : '⚫ OFF'}
          </div>
          
          <div className="button-group">
            <button 
              className="btn btn-on"
              onClick={handleY0On}
              disabled={loading || !state.connected}
            >
              🟢 WŁĄCZ Y0
            </button>
            
            <button 
              className="btn btn-off"
              onClick={handleY0Off}
              disabled={loading || !state.connected}
            >
              🔴 WYŁĄCZ Y0
            </button>
          </div>
          
          {loading && <p>⏳ Wysyłanie komendy...</p>}
        </div>

        <footer>
          <p>Stan Y0: {state.y0 ? 'WŁĄCZONE ✅' : 'WYŁĄCZONE ❌'}</p>
          <p>Stan X0: {state.x0 ? 'WŁĄCZONE ✅' : 'WYŁĄCZONE ❌'}</p>
        </footer>
      </header>
    </div>
  );
}

export default App;
```

### 3.4 Style (src/App.css)

Zastąp zawartość `src/App.css`:

```css
.App {
  text-align: center;
  background-color: #282c34;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: white;
}

.App-header {
  max-width: 800px;
  width: 90%;
  padding: 40px;
}

h1 {
  font-size: 3em;
  margin-bottom: 20px;
  color: #61dafb;
}

h2 {
  font-size: 1.8em;
  margin: 20px 0;
  color: #ffd700;
}

/* Status połączenia */
.connection-status {
  padding: 15px 30px;
  border-radius: 10px;
  font-size: 1.3em;
  font-weight: bold;
  margin: 20px 0;
  transition: all 0.3s ease;
}

.connection-status.connected {
  background-color: #28a745;
  box-shadow: 0 0 20px rgba(40, 167, 69, 0.5);
}

.connection-status.disconnected {
  background-color: #dc3545;
  box-shadow: 0 0 20px rgba(220, 53, 69, 0.5);
}

/* Sekcje */
.input-status,
.output-control {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 15px;
  padding: 30px;
  margin: 20px 0;
  backdrop-filter: blur(10px);
}

/* Wskaźnik */
.indicator {
  font-size: 4em;
  margin: 20px 0;
  padding: 30px;
  border-radius: 50%;
  width: 150px;
  height: 150px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 20px auto;
  transition: all 0.3s ease;
}

.indicator.active {
  background: radial-gradient(circle, #ff4444, #cc0000);
  box-shadow: 0 0 40px rgba(255, 68, 68, 0.8);
  animation: pulse 2s infinite;
}

.indicator.inactive {
  background: radial-gradient(circle, #444, #222);
  box-shadow: 0 0 20px rgba(0, 0, 0, 0.5);
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.05); }
}

/* Przyciski */
.button-group {
  display: flex;
  gap: 20px;
  justify-content: center;
  margin: 30px 0;
}

.btn {
  font-size: 1.5em;
  padding: 20px 40px;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  font-weight: bold;
  transition: all 0.3s ease;
  text-transform: uppercase;
}

.btn:hover:not(:disabled) {
  transform: translateY(-3px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

.btn:active:not(:disabled) {
  transform: translateY(0);
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-on {
  background: linear-gradient(135deg, #28a745, #20c997);
  color: white;
}

.btn-on:hover:not(:disabled) {
  background: linear-gradient(135deg, #20c997, #28a745);
}

.btn-off {
  background: linear-gradient(135deg, #dc3545, #c82333);
  color: white;
}

.btn-off:hover:not(:disabled) {
  background: linear-gradient(135deg, #c82333, #dc3545);
}

/* Footer */
footer {
  margin-top: 40px;
  padding: 20px;
  border-top: 2px solid rgba(255, 255, 255, 0.1);
  font-size: 1.2em;
}

footer p {
  margin: 10px 0;
  color: #61dafb;
}
```

### 3.5 Uruchomienie Frontendu

```bash
npm start
```

Dashboard otworzy się automatycznie w przeglądarce: `http://localhost:3000`

---

## Część 4: Konfiguracja i Uruchomienie

### 4.1 Konfiguracja Sieci

**Komputer:**
```
IP: 192.168.1.10
Maska: 255.255.255.0
Brama: 192.168.1.1
```

**PLC:**
```
IP: 192.168.1.100
Maska: 255.255.255.0
Brama: 192.168.1.1
```

### 4.2 Test Połączenia

**Ping PLC z komputera:**

```bash
ping 192.168.1.100
```

Powinieneś zobaczyć:
```
Reply from 192.168.1.100: bytes=32 time<1ms TTL=64
```

### 4.3 Uruchomienie Kompletnego Systemu

**Terminal 1 (Backend):**
```bash
cd plc-dashboard
npm start
```

**Terminal 2 (Frontend):**
```bash
cd plc-dashboard/client
npm start
```

---

## Część 5: Testowanie

### 5.1 Test 1: Włączenie Y0

1. **Otwórz dashboard:** `http://localhost:3000`
2. **Sprawdź status:** Powinien być 🟢 PLC Połączony
3. **Kliknij przycisk:** 🟢 WŁĄCZ Y0
4. **Obserwuj:**
   - Wskaźnik Y0 zmienia się na 🔴 ON
   - Lampka na PLC (podłączona do Y0) zapala się
   - W terminalu backend: `✅ Y0 = ON`

### 5.2 Test 2: Wyłączenie Y0

1. **Kliknij przycisk:** 🔴 WYŁĄCZ Y0
2. **Obserwuj:**
   - Wskaźnik Y0 zmienia się na ⚫ OFF
   - Lampka na PLC gaśnie
   - W terminalu backend: `✅ Y0 = OFF`

### 5.3 Test 3: Odczyt X0

1. **Przytrzymaj przycisk** podłączony do X0 (lub zewrzyj X0 z COM)
2. **Obserwuj dashboard:**
   - Wskaźnik X0 zmienia się na 🟢 HIGH
   - Stan X0: WŁĄCZONE ✅
3. **Puść przycisk:**
   - Wskaźnik X0 zmienia się na ⚫ LOW
   - Stan X0: WYŁĄCZONE ❌

### 5.4 Test API (opcjonalnie)

**Odczyt stanu:**
```bash
curl http://localhost:3001/api/state
```

**Włącz Y0:**
```bash
curl -X POST http://localhost:3001/api/y0/on
```

**Wyłącz Y0:**
```bash
curl -X POST http://localhost:3001/api/y0/off
```

---

## Rozwiązywanie Problemów

### Problem: "PLC Rozłączony" 🔴

**Przyczyny i rozwiązania:**

1. **Nieprawidłowy IP:**
   - Sprawdź `.env`: `PLC_HOST=192.168.1.100`
   - Sprawdź IP w GX Works3
   - Ping: `ping 192.168.1.100`

2. **Firewall blokuje port 502:**
   ```bash
   # Windows (jako Administrator)
   netsh advfirewall firewall add rule name="Modbus TCP" dir=in action=allow protocol=TCP localport=502
   ```

3. **Modbus nie włączony w PLC:**
   - GX Works3 → Parameter → Ethernet → Protocol: Modbus/TCP
   - Unit ID = 1

4. **PLC w STOP:**
   - GX Works3 → Remote Operation → RUN

### Problem: Przyciski nie działają

1. **Backend nie odpowiada:**
   ```bash
   curl http://localhost:3001/api/health
   ```
   
2. **CORS error:**
   - Sprawdź czy backend ma `app.use(cors())`

3. **WebSocket nie połączony:**
   - F12 (DevTools) → Console
   - Szukaj: `WebSocket połączony`

### Problem: Y0 się nie zmienia

1. **Sprawdź adres Modbus:**
   - FX5U: Y0 = 1280 (0x0500)
   - Inne PLC mogą mieć inne adresy!

2. **Sprawdź program w PLC:**
   ```
   |---[ M10 ]---( Y0 )---|
   ```
   Lub w innym miejscu coś nadpisuje Y0

3. **Test Modbus ręcznie:**
   ```javascript
   // W Node.js REPL
   const ModbusRTU = require('modbus-serial');
   const client = new ModbusRTU();
   await client.connectTCP('192.168.1.100', { port: 502 });
   client.setID(1);
   await client.writeCoil(1280, true); // Włącz Y0
   ```

### Problem: X0 zawsze pokazuje LOW

1. **Sprawdź okablowanie:**
   - X0 musi być podłączony do COM (masa)

2. **Sprawdź adres:**
   - FX5U: X0 = 1024 (0x0400)

3. **Użyj M0 zamiast X0:**
   ```javascript
   // W server.js zamień:
   const result = await modbusClient.readCoils(ADDRESSES.M0, 1);
   ```
   
   ```
   // W PLC:
   |---[ X0 ]---( M0 )---|
   ```

---

## 📚 Podsumowanie

Gratulacje! 🎉 Stworzyłeś kompletny system zdalnego sterowania PLC:

✅ **Program PLC** - odbiera komendy z Modbus  
✅ **Backend Node.js** - komunikuje się z PLC przez Modbus TCP  
✅ **Dashboard React** - interfejs użytkownika w przeglądarce  
✅ **Real-time updates** - WebSocket dla natychmiastowych aktualizacji  

### Co dalej?

**Rozszerzenia:**
- Dodaj więcej wyjść (Y1, Y2, Y3...)
- Dodaj wykresy (np. Chart.js)
- Dodaj historię zdarzeń
- Dodaj autoryzację użytkowników
- Dodaj alarmy i powiadomienia
- Dodaj sterowanie PID
- Podłącz czujniki analogowe (rejestry D)

**Bezpieczeństwo:**
- Dodaj HTTPS
- Dodaj autentykację JWT
- Ogranicz dostęp do API
- Dodaj logi audytowe

**Deployment:**
- Hostuj na Raspberry Pi
- Użyj Docker
- Deploy na VPS (DigitalOcean, AWS)

---

## 📞 Potrzebujesz Pomocy?

Jeśli coś nie działa:
1. Sprawdź logi w terminalu (backend)
2. Sprawdź Console w przeglądarce (F12)
3. Sprawdź status w GX Works3 (Monitor)
4. Zrób test ping do PLC
5. Sprawdź czy firewall nie blokuje portu 502

---

**Powodzenia! 🚀**
