This is the infrastructure guide for local devs and operators  

- The minimum setup is the backend code + a database
- Extra features selection and scaling strategy is left to the operator

# Minumum setup
## Backend code
- This repo
- Its a Quart web server
- It uses Hypercorn for the ASGI protocol

### Dependencies
#### System python
- Not recommended
- Distro specific packages need to be installed
#### Virtualenvs
- `python -m venv venv ; source venv\bin\activate ; pip install -r requirements.txt`

### Docker image

## DB 
- Currently has support for Mysql 5.7+/Mariadb 10+ and SQlite
- For live setups, Mysql 8.4 or MariaDB 10.11 is recommended

# Extra features


## Search engines
- Uses the sql engine's `select ... where ... like '%search%terms%';` by default
	- Very inefficient
- Select one of meili, typesense or lnx

## HTTPS
- For live setups it is recommended to use a reverse proxy such as nginx, caddy or traefik
	- Alleviates the need for hypercorn to handle https

## Scrapper
- Please use an asagi schema compatible scraper
	- Example: neofuuka

# Scaling options
## Single node
### Hypercorn
- Use the -w option to set the number of workers
- Brittle, a 502 error could bring down the whole thing

### Supervisor
- Process manager most commonly used in the python ecosystem

### Circus
- Process manager by Mozilla

### SystemD
- General process manager (and many other things) on linux

### Docker compose
- Pros: many people know how to run it
- Cons: annoying for unix sockets

## Multi node
### Kubernetes