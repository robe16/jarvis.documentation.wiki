* [Get configuration](#get-configuration)
* [UI home page](#ui-home-page)
* [UI configuration](#ui-home-page)
* [UI modules](#ui-modules)
* [UI images](#ui-images)
* [UI resource](#ui-resource)

### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "kitchen_mirrorui,
        "name_long": "Kitchen MirrorUI",
        "name_short": "Kitchen Mirror",
        "groups": ["Kitchen"],
        "subservices": []
    }

### UI home page

GET `/`

![mirrorui-screenshot](https://github.com/robe16/jarvis.documentation/blob/master/images/screenshots/jarvis.mirrorui.screenshot.general.png)

**Figure: Screenshot of user interface**

### UI configuration

GET `/config/config.js`

_TODO_

### UI modules

GET `/services/<service>/<filename>`

_TODO_

### UI images

GET `/images/<type>/<filename>`

Returns an image as per type (folder within webfiles/images directory) and filename.

### UI resources

GET `/static/<type>/<filename>`

Other web resources, such as .css and .js files are also requested by the web browser. The URI will be identical to the folder structure that the files are saved in along side the index.html file.