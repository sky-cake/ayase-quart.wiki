- Pick a search engine
- Start its docker compose file
- Set connection values in `configs.py`
- In the AQ UI
	- Go to `/index_search_config`
	- Create an index 
		- Select the first radio button
		- Hit run
		- Should be instant
	- Ingest some data
		- Select the second radio button
		- Select the smallest board in the checkbox list of boards
		- Hit run
		- Up to 120 second timeout to ingest selected board
	- Go to `/index_search`
		- Put a search term in the comment box
		- Select the board you indexed
		- Hit search

# Engines
- They all use filesystem data, mount the allocated volume correctly
- Many of them will report home analytics by default
	- Remember to opt out
- All of them are http protocol
	- Manticore also provides mysql protocol
- Most of them provide auth, only typesense forces it
- Compose file notes
	- `network_mode: host` to skip docker's network stack
	- `stdin_open: true` to force forward ctrl-c

## Meili
- Default port: `7700`

```yml
services:
  meili:
    image: getmeili/meilisearch:v1.8
    network_mode: 'host'
    stdin_open: true
    environment:
      MEILI_ENV: development # for the gui
        # MEILI_MASTER_KEY: 'hereisalongproductionkey'
      MEILI_NO_ANALYTICS: 'no' # not sure this does anything
      MEILI_LOG_LEVEL: 'WARN'
    command: "meilisearch --no-analytics"
    volumes:
      - ./data:/meili_data
```

### configs.py
```python
index_search_provider = IndexSearchType.meili
index_search_host = 'http://localhost:7700'.strip('/')
index_search_auth_key = ''
index_search_config = dict(
    headers={
        'content-type': 'application/json',
        # 'Authorization': f'Bearer {index_search_auth_key}',
    }
)
```

## Typesense
- Default port: `8108`
- Auth is mandatory
```yml
services:
  typesense:
    image: typesense/typesense:26.0
    network_mode: 'host'
    stdin_open: true
    command: '--data-dir /data --api-key=typesense --enable-cors'
    volumes:
      - ./data:/data
```

### configs.py
```python
index_search_provider = IndexSearchType.typesense
index_search_host = 'http://localhost:8108'.strip('/')
index_search_auth_key = 'typesense'
index_search_config = dict(
    headers={
        'content-type': 'application/json',
        'X-TYPESENSE-API-KEY': index_search_auth_key,
    }
)
```

## LNX
- Default port: `8000`
- Version 0.10.0(latest) doesn't work
- Version 0.9.0 works but uses an older tantivy version
	- Querying is more verbose
- Auth key doesn't seem to be required to connect (in 0.9.0)...

```yml
services:
  lnx:
    image: chillfish8/lnx:0.9.0
    # image: chillfish8/lnx:latest
    network_mode: 'host'
    stdin_open: true
    environment:
      - AUTHORIZATION_KEY=hello
      - LOG_LEVEL=info
    volumes:
      - "./data:/etc/lnx/index"
```

### configs.py
```python
index_search_provider = IndexSearchType.lnx
index_search_host = 'http://localhost:8000'.strip('/')
index_search_auth_key = 'hello'
index_search_config = dict(
    headers={
        'content-type': 'application/json',
        # 'Authorization': index_search_auth_key,
    }
)
```

## Quickwit
- Default port: `7280`
```yml
services:
  quickwit:
    image: quickwit/quickwit:0.8.2
    network_mode: host
    stdin_open: true
    environment:
      QW_DISABLE_TELEMETRY: 1
    command:
      - "run"
    volumes:
      - "./data:/quickwit/qwdata"
```

### configs.py
- Must always pass version in calls...
	- But only `major.minor`, not full like `0.8.2`

```python
index_search_provider = IndexSearchType.quickwit
index_search_host = 'http://localhost:7280'.strip('/')
index_search_config = dict(
    version='0.8',
    headers={
        'content-type': 'application/json',
    }
)
```

## Manticore
- Default http port: `9308`
- Default mysql port: `9306`
```yml
services:
  manticore:
    image: manticoresearch/manticore
    network_mode: 'host'
    stdin_open: true
    environment:
      - EXTRA=1
    ulimits:
      nproc: 65535
      nofile:
         soft: 65535
         hard: 65535
      memlock:
        soft: -1
        hard: -1
    volumes:
      - ./data:/var/lib/manticore
```

### configs.py
```python
index_search_provider = IndexSearchType.manticore
index_search_host = 'http://localhost'.strip('/')
index_search_config = dict(
    http=dict(
        port=9908,
    ),
    headers={
        'content-type': 'application/json',
    },
    db=dict(
        port=9906,
    )
)
```
