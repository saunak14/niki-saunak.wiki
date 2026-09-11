# Subdomains

## Setup
1. Create a new A record pointing to server on [porkbun](https://porkbun.com/account/domainsSpeedy).
2. Create a docker container with port configuration in docker-composer. 8082:80 -> traffic on port 8082 of the server will be forwarded to port 80 of the container
3. Add [additional subdomain config](https://stackoverflow.com/a/62782197) with correct port to nginx on server. nikisaunak.com will be **last** in the list of servers.