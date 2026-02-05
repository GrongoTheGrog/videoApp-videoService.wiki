# Architectire

This repository is one of three microservices from a video streamer application. It's function is to receive http crud requests, handle the domain logic regarding videos, comments and likes, and also send events to a message broker, which is RabbitMQ, at the moment. It interacts with a blob store (S3) under a CDN (cloudfront). 