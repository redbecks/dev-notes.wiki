# Docker
- Show all Docker container `docker ps`
- Show container <host-ip-address> `docker inspect -f {{range.NetworkSettings.Networks}}{{.Gateway}}{{end}} <container-name>`

# xdebug
- Add `SAIL_XDEBUG_MODE=develop,debug,coverage` to `.env`
- Add `SAIL_XDEBUG_CONFIG="client_host=<host-ip-address>"` to `.env`
- Install xdebug helper extension in browser [xdebug Browser Extension](https://xdebug.org/docs/step_debug#web-application)

# Database GUI

# PSR-12

# An was ist zu denken?
- Welche Datenbank? eg. MariaDB
- CSS Framework? eg. Tailwind
- Git?
- 
