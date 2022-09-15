## Backend Document Page

***

### [Repository](https://github.com/Nearby-Project-Team/NestBackendServer)

### API Document

Backend Document is written by Postman. This link is published in the link [here](https://documenter.getpostman.com/view/20596012/UzdxzmiZ)

***

### Main Framework and library

* Main Framework: NestJS

|library|Description|
|------|------|
|Socket.IO|Library for Web Socket communication with frontend application|
|Multer & MulterS3|Library for saving voice and TTS Model file in the AWS S3|
|TypeORM|Typescript ORM Library for MySQL|
|Axios|HTTP/HTTPS Communication for Javascript|
|bcrypt|Hash encryption for user password|

***

### Environment Variable Settings

|Variable Name|Description|
|------|------|
|DATABASE_HOST|Database Host name|
|DATABASE_PORT|Database port|
|DATABASE_USER|Database Username|
|DATABASE_PASSWORD|Database user password|
|DATABASE_NAME|Database Schema name|
|REDIS_HOST|Redis Session Server host name|
|REDIS_PORT|Redis Session Server Port|
|REDIS_CHAT_HOST|Redis Publisher Server Host name for Chatbot|
|REDIS_CHAT_PORT|Redis Publisher Server port for Chatbot|
|MAILER_ADDRESS|Mail Server Email address for NodeMailer|
|MAILER_PASSWORD|Mail Server Password for NodeMailer|
|MAILER_HOST|Mail Server domain for NodeMailer|
|MAILER_USERNAME|Mail Server username for NodeMailer|
|BASE_URL|Base URL for Nearby Service|
|AWS_S3_BUCKET_NAME|S3 Bucket name|
|AWS_ACCESS_KEY|AWS Access key|
|AWS_SECRET_KEY|AWS Secret key|
|AWS_REGION|AWS Region|
|HTTP_TIMEOUT|HTTP Request Timeout(second)|
|HTTP_MAX_REDIRECTION|Max Redirection time for HTTP Request|
|CHATBOT_URL|Chatbot Server URL|
|TTS_URL|TTS Server URL|

***

### TODO (Further Works)

- [ ] JWT based User Authentication
- [ ] Performance tuning for audio stream transfer
- [ ] Additional User(Elderly/Caregiver) Verification Process (e.g. Email Verification)

### More information

For more information, check out the README page in the Nest Backend Repository