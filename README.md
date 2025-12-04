# AI Voice Agent for Automated Vendor Coordination

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.95+-green.svg)](https://fastapi.tiangolo.com/)
[![OpenAI](https://img.shields.io/badge/OpenAI-Realtime%20API-orange.svg)](https://openai.com/)
[![Twilio](https://img.shields.io/badge/Twilio-Voice%20%26%20SMS-red.svg)](https://www.twilio.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue.svg)](https://www.postgresql.org/)

## 🏗️ System Overview

This project implements an autonomous AI-powered calling system designed to navigate complex telephone workflows. It acts as an intelligent agent capable of placing outbound calls, navigating IVR (Interactive Voice Response) menus, and engaging in natural, bidirectional conversations to gather structured data.

The system leverages the **OpenAI Realtime API** for low-latency audio streaming and **Twilio** for telephony infrastructure, utilizing a WebSocket architecture to handle full-duplex audio with human-like turn-taking.

---

## 🚀 Key Features

### 1. Low-Latency Voice AI
* **Real-time Streaming:** Implements a WebSocket bridge between Twilio Media Streams and OpenAI's Realtime API (GPT-4o).
* **Natural Conversation:** Features advanced Voice Activity Detection (VAD) with server-side turn detection (400ms-2500ms silence thresholds) to handle interruptions and "barge-in" naturally.
* **Adaptive Persona:** Utilizes prompt caching and dynamic context injection to maintain a consistent agent persona capable of active listening (e.g., "let me think," "right").

### 2. Autonomous IVR Navigation
* **AI-Powered Traversal:** Combines regex pattern matching with LLM-based audio analysis to detect IVR menus.
* **Multi-Strategy DTMF:** Supports multiple methods for sending digits (Redirect bursts, Conference method, SendDigits API).
* **Path Optimization:** Learns from previous calls to prioritize successful navigation paths (e.g., Sales → Support → Operator).

### 3. Intelligent Routing & Data Extraction
* **Smart Channel Switching:** Automatically validates phone numbers to route mobile numbers to SMS workflows and landlines to Voice workflows.
* **Structured Output:** Extracts unstructured conversation data into strict JSON schemas for downstream integration.
* **Post-Call Processing:** Asynchronous pipeline for high-fidelity transcription (Whisper), summarization, and sentiment analysis.

---

## 🏛️ Architecture

The system follows an event-driven, asynchronous architecture.

```mermaid
sequenceDiagram
    participant User
    participant API as FastAPI Gateway
    participant Router as Routing Service
    participant Twilio
    participant WS as WebSocket Handler
    participant OpenAI as OpenAI Realtime

    User->>API: Initiate Contact Request
    API->>Router: Validate Number Type
    
    alt is Mobile
        Router->>Twilio: Send SMS
    else is Landline
        Router->>Twilio: Initiate Voice Call
        Twilio-->>WS: Open WebSocket Stream
        WS->>OpenAI: Establish Stream Session
        Note over WS, OpenAI: Bidirectional Audio (RTP to G.711)
        
        loop Conversation Loop
            Twilio->>WS: Raw Audio Stream
            WS->>OpenAI: Append Audio Buffer
            OpenAI->>WS: Audio Response + VAD Events
            WS->>Twilio: Playback Stream
        end
    end
