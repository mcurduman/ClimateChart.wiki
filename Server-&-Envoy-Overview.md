### Server

The ClimateChart server is a Python-based backend responsible for:

- Handling core business logic
- Managing users, authentication, and API keys
- Processing and storing weather data (MongoDB integration)
- Exposing gRPC APIs for client communication
- Modular architecture: services, repositories, models, interceptors (auth, logging)

### Envoy

Envoy acts as a proxy and API gateway:

- Routes external HTTP/gRPC requests to the backend server
- Manages traffic and provides security (rate limiting, authentication)
- Translates between gRPC and JSON (see `envoy/envoy_grpc_to_json.yaml`)
- Enables web clients and other consumers to use standard HTTP/JSON protocols
- inspo = https://medium.com/javarevisited/integrating-grpc-services-to-web-with-grpc-web-and-envoy-cbc43e528f50

**Together, the server and Envoy provide scalable, secure, and efficient climate data and user management.**