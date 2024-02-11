# Docker
- Show all Docker container `docker ps`
- Show container <host-ip-address> `docker inspect -f {{range.NetworkSettings.Networks}}{{.Gateway}}{{end}} <container-name>`

# xdebug
- Add `SAIL_XDEBUG_MODE=develop,debug,coverage` to `.env`
- Add `SAIL_XDEBUG_CONFIG="client_host=<host-ip-address>"` to `.env`

# Database GUI

# PSR-12

# 