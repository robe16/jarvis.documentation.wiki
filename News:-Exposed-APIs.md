* [Get configuration](#get-configuration)
* [Get headlines](#get-headlines)
* [Get news articles based on configured sources](#get-news-articles-based-on-configured-sources)
* [Get configuration update web UI](#get-configuration-update-web-ui)
* [Send configuration update](#send-configuration-update)

All child fields within the `articles` field will be as per newspi.org API schema.

### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "news,
        "name_long": "News",
        "name_short": "News",
        "groups": ["Info"],
        "subservices": [],
        "ui_links": [
            {"label": "Configuration",
            "description": "Update configuration for categories, countries, language and sources.",
            "uri": "/news/config.html"}
        ]
    }

### Get headlines

GET `/news/headlines/<option>`

Values for `option` are as follows, and will be populated using the values held in _config.json_:
* sources
* categories
* country
* language

Sample response as follows:

    {
        "articles": [...],
        "sources": {...}
    }

### Get News articles based on configured sources

GET `/news/sources/<option>`

Values for `option` are as follows, and will be populated using the values held in _config.json_:
* categories
* country
* language

Sample response as follows:

    {
        "sources": {
            "<id>": {...},
            ...
        }
    }

### Get configuration update web UI

GET `/news/config.html`

GET `/news/config.js`

Retrieves HTML and Javascript files for the web UI for the updating of configuration - categories, language, country and sources.

### Send configuration update

POST `/news/config/update`

Sends configuration to be updated in _config.json_ file.

Schema for the payload to be posted to the service as follows:

    {
        "type": "object",
        "sources": {"type" : "array", "items": {"type": "string"}},
        "categories": {"type": "array", "items": {"type": "string", "enum": ["business", "entertainment", "general", "health", "science", "sports", "technology"]}},
        "language": {"type" : "string", "enum": ["ar", "de", "en", ...]},
        "country": {"type" : "string", "enum": ["ae", "ar", "at", "au", ...]},
        "required": ["sources", "categories", "language", "country"]
    }

Example request as follows:

    {
        "language": "en",
        "sources": ["associated-press", "bbc-news", "new-scientist", "the-verge"],
        "country": "gb",
        "categories": ["general", "technology"]
    }