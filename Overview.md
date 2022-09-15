# TEAM Nearby Project Overview

***

### Software Architecture Diagram

***

![AIAudioSyncBackend-Contest Architectur.jpg](https://github.com/Nearby-Project-Team/NearbyDocs/blob/main/img/Architecture.jpg)

The diagram above explains our project's architecture. The Chatbot Server/TTS Server/Central Backend Server/DB Server are deployed in the On-premise Server and communicate with the flutter user application. The role of the each component is below:

* Central Backend Server: This backend server is for User Authentication/Authorization/Data processing. The central processing unit for our whole SW.
* Deep learning TTS Server: Train and Synthesize user's custom voice. 
* Chatbot Server: Chatbot server that generate dialogue for the elderly user.
* AWS S3: Storage for saving the User's voice and trained model files.
* Caregiver/Elderly Application: User Application for Caregiver and Elderly
* Relational Database Server: RDB for saving user data
* Redis: PubSub Messaging System for chatting between Caregiver, Elderly and Chatbot.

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
