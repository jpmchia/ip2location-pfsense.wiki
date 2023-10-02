## Getting started

This project requires Go to be installed. Follow the instrucions to download and install Go from: https://go.dev/doc/install. At the time of writing, the latest version is 1.21.1.

The backend service can be run on any platform and OS that supports Go, such as Linux, Windows, MacOS and FreeBSD. For all available ports, refer to: https://go.dev/dl/

## Additional requirements

The service also requires either Redis Stack or Redis server with Redis JSON module installed. Refer to https://redis.io/download/ for available options. It may be hosted on the same host as the backend-service, an existing instance, or a new instance on a different host. 

Please note that TLS / SSL support is not yet completed, so requests / repsonses between the service, pfSense and Redis are not encrypted and therefore it is recommended that either all three are deployed to the same host, or they are deployed on hosts within a private network. 


