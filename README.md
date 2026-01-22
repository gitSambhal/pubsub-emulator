# Local Pub/Sub Emulator Environment

This project sets up a local Google Cloud Pub/Sub emulator using Docker. It includes a RESTful API for message publishing/subscription and a Web UI for visualization.

## 📋 Prerequisites

* **Docker** & **Docker Compose** installed.
* **cURL** (for API interaction via terminal).

---

## 📂 File Structure

Ensure your project directory looks like this:

```text
.
├── docker-compose.yml   # The service definition
├── pubsub.json          # Auto-configuration for Topics & Subscriptions on startup
└── README.md            # This documentation
```

---

## ⚙️ Configuration Files

### 1. `docker-compose.yml`

```yaml
services:
  pubsub-emulator:
    image: quay.io/thekevjames/gcloud-pubsub-emulator:latest
    platform: linux/amd64
    container_name: pubsub-emulator
    ports:
      - "8681:8681"
    environment:
      - PUBSUBC_CONFIG=/app/pubsub.json
    volumes:
      - ./pubsub.json:/app/pubsub.json
    restart: unless-stopped

  pubsub-emulator-ui:
    # The UI allows you to manually create topics/subscriptions
    # and publish messages directly from the browser.
    image: ghcr.io/neoscript/pubsub-emulator-ui:latest
    container_name: pubsub-emulator-ui
    depends_on:
      - pubsub-emulator
    ports:
      - "4200:80"
    environment:
      - PUBSUB_EMULATOR_HOST=pubsub-emulator:8681
    restart: unless-stopped
```

### 2. `pubsub.json`
**Note:** This file is used to **automatically create** the Pub/Sub resources (Topics & Subscriptions) when the container starts. If you change this file, you must restart the container to apply changes.

```json
[
  {
    "project": "my-project",
    "topic": "my-topic",
    "subscriptions": [
      {
        "name": "my-sub"
      }
    ]
  }
]
```

---

## 🔌 Connecting Your App

To force your application (Python, Node.js, Java, Go, etc.) to communicate with this local emulator instead of the real Google Cloud Pub/Sub, you must set the following environment variable on your machine before running your app.

**Linux / Mac:**
```bash
export PUBSUB_EMULATOR_HOST=localhost:8681
# Now run your app
node index.js
```

**Windows (PowerShell):**
```powershell
$env:PUBSUB_EMULATOR_HOST="localhost:8681"
# Now run your app
node index.js
```

**Windows (CMD):**
```cmd
set PUBSUB_EMULATOR_HOST=localhost:8681
:: Now run your app
node index.js
```

> **Note:** The Google Cloud Client Libraries automatically detect this variable and switch the connection to localhost.

---

## 🚀 How to Run

1.  **Start the services:**
    ```bash
    docker-compose up -d
    ```

2.  **Access the Environment:**
    * **Emulator API:** [http://localhost:8681](http://localhost:8681)
    * **Emulator UI:** [http://localhost:4200](http://localhost:4200)
        * *Use the UI to visually check if `pubsub.json` resources were created.*
        * *You can also use the UI to **manually create** new topics or **publish test messages** without using curl.*

---

## 📡 API Usage (cURL)

The emulator mimics the Google Cloud Pub/Sub REST API.
**Important:** The `data` payload in Pub/Sub messages must be **Base64 encoded**.

### 1. Publish a Message
Sends a JSON payload (`{"status": "active"}`) to the topic.

**Linux / MacOS:**
```bash
curl -X POST \
  http://localhost:8681/v1/projects/my-project/topics/my-topic:publish \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [
      {
        "data": "'"$(echo -n '{"status": "active"}' | base64)"'"
      }
    ]
  }'
```

**Windows (PowerShell):**
*Note: You must manually Base64 encode the string first.*
* `{"status": "active"}` → `eyJzdGF0dXMiOiAiYWN0aXZlIn0=`

```bash
curl -X POST "http://localhost:8681/v1/projects/my-project/topics/my-topic:publish" ^
  -H "Content-Type: application/json" ^
  -d "{\"messages\": [{\"data\": \"eyJzdGF0dXMiOiAiYWN0aXZlIn0=\"}]}"
```

### 2. Pull Messages (Listen)
Retrieves messages from the subscription.

```bash
curl -X POST \
  http://localhost:8681/v1/projects/my-project/subscriptions/my-sub:pull \
  -H "Content-Type: application/json" \
  -d '{
    "returnImmediately": true,
    "maxMessages": 10
  }'
```

**Response Example:**
```json
{
  "receivedMessages": [
    {
      "ackId": "projects/my-project/subscriptions/my-sub:1",
      "message": {
        "data": "eyJzdGF0dXMiOiAiYWN0aXZlIn0=", 
        "messageId": "1",
        "publishTime": "2023-10-27T12:00:00Z"
      }
    }
  ]
}
```
> To read the message content, decode the `data` string from Base64.

### 3. Acknowledge a Message
Acknowledging removes the message from the subscription queue so it isn't received again.

```bash
curl -X POST \
  http://localhost:8681/v1/projects/my-project/subscriptions/my-sub:acknowledge \
  -H "Content-Type: application/json" \
  -d '{
    "ackIds": ["YOUR_ACK_ID_FROM_PULL_RESPONSE"]
  }'
```

