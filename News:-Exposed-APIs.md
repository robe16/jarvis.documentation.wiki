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
        "subservices": []
    }

### Get Headlines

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

### Get News articles based on configured Sources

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