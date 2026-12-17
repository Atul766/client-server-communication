# Client–Server Communication — Web Demo

A two-panel browser demo inspired by the supplied Python socket-programming files. The Server and Client panels appear side by side in one webpage and exchange messages through a Python WebSocket backend.

## Features
- Side-by-side Server and Client panels
- Connect/disconnect each role independently
- Send messages from Client to Server and replies from Server to Client
- Connection status and timestamped message logs
- Responsive layout for desktop and mobile

## Requirements
- Python 3.10+
- FastAPI
- Uvicorn


   **Windows**
   ```bash
   py -m venv .venv
   .venv\Scripts\activate
   ```

   **macOS / Linux**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Start the app:

   ```bash
   python app.py
   ```

5. Open http://127.0.0.1:8000 in your browser.
6. Click **Connect server** and **Connect client**. Send a message from the Client panel, then reply from the Server panel.

## Project structure

```text
client-server-web-demo/
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── static/
│   └── index.html
└── original_python/
    ├── server.py
    └── client.py
```

## How it works

The supplied `server.py` and `client.py` use Python TCP sockets and terminal input/output. A browser cannot run those terminal scripts directly. This web version keeps the same client/server communication idea but uses WebSockets between the browser panels and a Python FastAPI application.

The two panels are separate WebSocket connections to the Python backend. The backend forwards each message to the other role. This is a learning/demo implementation, not a production chat service; it supports one active connection per role.

## Original terminal version

The original scripts are preserved in `original_python/` for reference. They use the private LAN address `192.168.43.1` and port `8080`; change the IP to the server machine's reachable address before running them on a different network. Ensure the port is allowed by the firewall.



The app runs locally by default. To make it public, deploy the FastAPI app on a host that supports persistent WebSocket connections and configure its start command as `uvicorn app:app --host 0.0.0.0 --port $PORT` (or the host's required port variable).

