# Architecture

This repository is one of three microservices from a video streamer application. It's function is to receive http crud requests, handle the domain logic regarding videos, comments and likes, and also send events to a message broker, which is RabbitMQ, at the moment. It interacts with a blob store (S3) under a CDN (cloudfront). It uses MongoDB Atlas as a database.

<img width="722" height="471" alt="Untitled Diagram drawio (1)" src="https://github.com/user-attachments/assets/d9a2ef0a-9f4e-4e59-9a85-caa1dfc40f3b" />

