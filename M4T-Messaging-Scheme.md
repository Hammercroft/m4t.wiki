*(If latest release is still older than Oct 23, 2025 - then disregard this page...)*

# Overview
The M4T messaging model is built around a 1:1 communication structure. Each peer sends messages to the other by:
- Composing a **payload** consisting of:
  - a **transient message ID** (big-endian signed 16-bit integer),
  - a **session discriminator** (big-endian signed 16-bit integer),
  - a **UTF-8 encoded message string**.  
- Delivering the payload over UDP to the peer's known listening address and port.

The entire payload must not exceed 800 bytes.
The session discriminator must be a value of zero.

The transient message ID should be retained in memory for at least 30 seconds or until after 64 messages have been received, in order to aid in identifying re-transmissions of the same message. *Due to the limitations of delivery via UDP, retransmission may be necessary to ensure that the message will reach the recipient.*

This model can be extended using a **chat hub**, which mediates between multiple users (effectively forming a client-server relationship). To participate:

1. Clients send a **`SALVE` semaphore message** to the hub's listening address and port.
2. The hub replies with an **`E2SALVE` semaphore message**, confirming that the client is recognized.  
   Clients must then include the **session discriminator** provided by the hub in all subsequent payloads.  

The hub does not proactively send payloads to unknown participants.  

Chat hubs primarily relay messages from known participants (sessions) to other sessions. They can also:

- Issue messages as themselves (server messages).
- Handle received command or semaphore messages to trigger specific behaviors.

---

# Message Types

There are **four types of messages**, distinguished by their prefixes:

1. **Local commands** (`.`)  
   - Trigger program behavior locally.  
   - Should be ignored if received over the network.

2. **Commands** (`/`)  
   - Self-descriptive instructions for the chat program.

3. **Semaphores** (`|^~`)  
   - Trigger program behavior automatically.  
   - Should **not be displayed to the user**.

4. **Chat messages**  
   - Any message **without a prefix**.

---

# Standard Semaphores

## Salve Semaphore
Indicates the sender is active.

`|^~SALVE <self>`

**Where**:
  - `<self>`: a self-identifying token string.

> **Note:** Ideally, `<self>` should be a token based on the sender's MAC address and the startup time of the chat program in milliseconds.  The sender should always send the same `<self>` string and should be retained in the sender's memory for the duration of the sender's chat program lifetime.

## Simple Et Tu Salve
Acknowledges the other peer’s identity. Also indicates that the sender is also active.

`|^~E2SALVE <acknowledged_token> <self>`

**Where**:
  - `<acknowledged_token>`: the acknowledged identity token of the other peer.
  - `<self>`: a self-identifying hash string.

> **Note:** Ideally, token strings should be based on the sender/receiver's MAC address and the startup time of the chat program in milliseconds.  The `<self>` string must remain constant for the program’s lifetime.

## Chat Hub Et Tu Salve
Acknowledges a user joining the hub and assigns a session discriminator.

`|^~E2SALVE <acknowledged_token> <self> <session>`

**Where**:
  - `<acknowledged_token>`: the acknowledged identity of the other peer.
  - `<self>`: hub’s identifying token string.
  - `<session>`: session discriminator number that the client must use in all subsequent payloads.

> **Note:** **Note:** Ideally, token strings should be based on the client/hub's MAC address and the startup time of the chat program in milliseconds. The hub should always send the same `<self>` string and retain it for the duration of its lifetime.

## General Message Acknowledgement (GMA)
Indicates a *chat message* has been received.

`|^~ACK <msg_id> <session> <acknowledged_msg>`

**Where**:
  - `<msg_id>`: transient message ID of the acknowledged payload.
  - `<session>`: session discriminator from the acknowledged payload.
  - `<acknowledged_msg>`: content of the acknowledged chat message (may be modified to include hub-specific decorations, such as nicknames).

> **Note:** The message modification may be necessary for clients in hubs to see their own messages with appropriate context.

## Keep-Alive Semaphore
Signals connectivity, sent periodically (ideally every 3 seconds).

`|^~KA`

**Where**:
  - No parameters.

> **Note:** No reply is required. Internally, used to update the peer's "last payload time."

---

# Standard Communication Contracts

## Simple Greeting

- A peer sends a **SALVE** semaphore.  
- The receiver replies with **E2SALVE**.  
- Both peers now know that they have an active connection.

## Hub Onboarding

- A client sends a **SALVE** semaphore.  
- The hub replies with **E2SALVE**, including a **session discriminator**.  
- The client is registered as a session, and will now be a recipient for relayed messages. 
- The client must use the assigned **session discriminator** for all subsequent payloads.