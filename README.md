# RabbitMQ With ASP.NET Core Web API

This project demonstrates RabbitMQ integration with ASP.NET Core Web API using Producer and Consumer APIs.

## Technologies Used

- ASP.NET Core Web API
- RabbitMQ
- RabbitMQ.Client
- C#

---

# RabbitMQ Concepts Used

- Producer
- Consumer
- Exchange
- Queue
- Routing Key
- Message Publishing
- Message Consuming

---

# RabbitMQ Setup

## 1. Install Erlang OTP

Download and install Erlang OTP.

## 2. Install RabbitMQ Server

Download and install RabbitMQ Server.

## 3. Enable RabbitMQ Management Plugin

Open RabbitMQ Command Prompt and run:

```powershell
rabbitmq-plugins enable rabbitmq_management
```

Start RabbitMQ service:

```powershell
rabbitmq-service start
```

---

# RabbitMQ Dashboard

URL:

```text
http://localhost:15672
```

Username:

```text
guest
```

Password:

```text
guest
```

---

# NuGet Package

Install package:

```powershell
Install-Package RabbitMQ.Client
```

---

# API Endpoints

## Send Messages

POST

```text
/api/queue
```

This API publishes 100 messages to RabbitMQ queue.

---

## Receive Messages

GET

```text
/api/queue
```

This API consumes messages from RabbitMQ queue.

---

# Queue Details

| Property      | Value        |
|---            |---           |
| Queue Name    | HarshalQueue |
| Exchange Name | HarshalExchange |
| Routing Key   | Testkey      |

---

# Project Flow

1. Producer API sends messages
2. RabbitMQ Exchange receives messages
3. Exchange routes messages to Queue
4. Consumer API reads messages from Queue

---

# Author

Harshal