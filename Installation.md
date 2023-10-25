## Getting started

This project requires Go to be installed. Follow the instrucions to download and install Go from: https://go.dev/doc/install. At the time of writing, the latest version is 1.21.1.

The backend service can be run on any platform and OS that supports Go, such as Linux, Windows, MacOS and FreeBSD. For all available ports, refer to: https://go.dev/dl/

## Additional requirements

The service also requires either Redis Stack or Redis server with Redis JSON module installed. Refer to https://redis.io/download/ for available options. It may be hosted on the same host as the backend-service, an existing instance, or a new instance on a different host. 

It is possible to deploy both the Redis cache and the backend service to the same host and also possible to install them on the pfSense itself, they should however be deployed to hosts connected in some way to the pfSense, preferably within a private network with external connectivity to the internet. 


