This is the repo architecture for devs  

- It's still in its infancy (under 5K loc)
	- Subject to lots of changes
- It's a web service
- The "box" model looks like this:
	- Hypercorn: HTTP protocol <-> ASGI
		- Quart: ASGI Compatible framework
			- Blueprints: http routing
				- Requests/responses handlers
					- Web agnostic python code

# Entry points
## Web service
- `main.py` module

## Search engine management
- `search/__main__.py`

# General directories
## `/templates` (Its a mess)
- All the templates are in the  dir
- There are 3 Jinja environments, all pointing to said dir
	- One is managed by Quart
	- One is used just to for the overall search engine results page frame
		- Because loading it from quart is too slow
	- Another one is used for rendering post results for injection to search results page frame
		- Disabled html escaping for more perf
			- escaping is done in python for user input fields

## `/static`
- Contains the CSS, JS and icons used by 4chan for on page behavior
- `/images` is used in dev mode to hold post thumbnails and full size media
- Referenced by templates

## `/db`
- Database connector related code

## `/search`
- Search engine related code
### `/search/providers`
- Implementation for integration of any search provider
- Interface to implement is in baseprovider.py
	- Simply inherit from it and implement all the methods that have `raise NotImplementedError`

### `/search/highlighting.py`
- Search result highlighting code
- Its better for scalability/control to do it in python

### `/search/pagination.py`
- For generating the page buttons at the bottom of search results page

### `/search/query.py`
- A query object used by search engine providers, for separation of concerns
- Parse HTTP query params into this object
- Then implement providers search against this object

### `/search/loader.py`
- Used to index posts
	- aka: shovel posts from the db into the search engine
- Is not in charge of doing unique checks, each search engine has its own strategy
- Processes them in block of threads
	- To make quotelink/backlink processing more efficient
- Grabs all the data necessary to render a post in the search results page
	- So that we don't need to do any db calls for search results on recall

# Various files
## `blueprint_{section}.py`
- Quart routing and request handlers, by section
	- app is the general public accessible
	- api is for the json api
	- admin is for admin/operators/moderators
## `asagi_converter.py`
- Junk drawer of code for various problems
	- started as conversions between asagi storage schema and internal model
	- query fragment generators
	- post parsing & rendering

## `utils.py`
- Another junk drawer file, will probably be refactored away

## `operate_within_app_context.py`
- Not sure why Quart must be attached to the sql connectors.
