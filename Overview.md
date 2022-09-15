# TEAM Nearby Project Overview

***

### Software Architecture Diagram

***

![AIAudioSyncBackend-Contest Architectur.jpg](https://github.com/Nearby-Project-Team/NearbyDocs/blob/main/img/Architecture.jpg)
***

### Development and deployment environment

***

|Part|Tech Stack|Environment|
|------|------|------|
|Frontend|Dart + Flutter|Cross-platform(IOS + Android)|
|Backend|Javascript + NestJS|On-premise Server|
|Chatbot|Python3 + Pytorch|On-premise Server|
|Text-to-Speech|Python3 + Pytorch|On-premise Server|
|Database|MySQL|On-premise Server|
|Object Storage|S3|AWS S3|

***

### Main Tech. Stack

|Library|Description|
|------|---|
|Socket.IO|Websocket for TTS Chatting|
|Pytorch|Deep learning Library for Text-to-Speech and Chatbot|

***

### System Description

* Elderly Chatbot Service with custom voice TTS
* The synthesized Audio Streams are transferred through Web socket connection real time.
* The Caregiver can manage multiple Elderly and communicate with them.

***

### TODO (Further Works)

**Backend**

- [ ] JWT Based User Authentication
- [ ] Performance tuning for Audio transfer

**Frontend**
**Chatbot**

- [ ] Fully Deep learning Chatbot System

**Text-to-Speech**

***

### Other Pages

- [Backend](https://github.com/Nearby-Project-Team/NearbyDocs/wiki/Backend)
- Frontend
- [Chatbot](https://github.com/Nearby-Project-Team/NearbyDocs/wiki/Chatbot)
- TTS
