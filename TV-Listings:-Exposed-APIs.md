* [Get configuration](#get-configuration)
* [Get TV Listings](#get-tv-listings)
  * [All channels](#all-channels)
  * [Specified channel](#specified-channel)

All child fields within the `articles` field will be as per bleb.org API schema.

### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "tvlistings,
        "name_long": "TV Listings",
        "name_short": "TV Listings",
        "groups": ["Info", "Home Cinema"],
        "subservices": [],
        "ui_links": []
    }

### Get TV Listings

#### All channels

GET `/tvlistings/all`

Sample response as follows:

    TODO

#### Specified channel

GET `/weather/channel/<channame>`

The `channame` variable will be the channel name as used consistant across the Jarvis systems (i.e. same as Jarvis:Virgin Media, etc.)

Sample response as follows:

    TODO