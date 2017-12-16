
Contents:
* [Overview](#overview)
* [Configuration](#configuration)
* [Exposed APIs](#exposed-apis)
* [Consumed APIs](#consumed-apis)
* [Development and Deployment](#development-and-deployment)

# Overview

Link to repository: https://github.com/robe16/jarvis.virginmeda_tivo

![tv_lg_netcast](https://github.com/robe16/jarvis.documentation/blob/master/images/design/jarvis.virginmeda_tivo.jpg)
**Figure: Service interface overview**

***

### Developer documentation for TiVo devices

Online documentation: _TODO_

# Configuration

Service configuration should be located either directly in the `/config/config.json` directory, or Docker volume mapping should be used to ensure it is accessible via the Python script.

The configuration file should be structured as follows:

    {
        "service_id": "lounge_tivo",
        "name_long": "Lounge Virgin Media",
        "name_short": "Virgin Media",
        "groups": [
            "Lounge"
        ],
        "subservices": [],
        "details": {
            "mak": "1234567890",
            "pin": "0000",
            "ipaddress": "192.168.0.xxx",
            "package": [
                "Full House",
                "movies_sky"
            ]
        }
    }

# Exposed APIs

### Get configuration

GET `/config`

Returns configuration information of the service.

Sample response as follows:

    {
        "service_id": "lounge_tivo,
        "name_long": "Lounge Virgin Media",
        "name_short": "Virgin Media",
        "groups": ["Lounge"],
        "subservices": []
    }

### Get commands

GET `/commands`

Returns a list of available commands that can be sent to the service using the POST /command API.

Sample response as follows:

    {
        "commands": ["power",
                     "1",
                     "2",
                     "3",
                     "4",
                     "5",
                     "6",
                     "7",
                     "8",
                     "9",
                     "0",
                     "home",
                     "livetv",
                     "myshows",
                     "info",
                     "zoom",
                     "guide",
                     "subtitles",
                     ...]
    }

### Send command

POST `/command`

Sends command to the device, returning a HTTP status code in response.

Sample payload to be posted to the service as follows:

    {
        "command": "<command as per GET commands list>"
    }

### Get channels

GET `/channels`

Returns a list of channels that can be sent to the service using the POST /channel API.

Sample response as follows:

    {
        "channels": {"BBC One": {"sd": True, "hd": True},
                     "BBC Two": {"sd": True, "hd": True},
                     "ITV": {"sd": True, "hd": True},
                     "Channel 4": {"sd": True, "hd": True},
                     "Channel 5": {"sd": True, "hd": True},
                     "Sky 1": {"sd": True, "hd": False},
                     "Sky 2": {"sd": True, "hd": False}
                     ...}
    }

### Send channel

POST `/channel`

Sends channel to the device, returning a HTTP status code in response.

Sample payload to be posted to the service as follows:

    {
        "channel": "<channel name as per GET channels list>"
    }

### Get current channel

GET `/channel`

Returns a the current channel from the device.

Sample response as follows:

    {
        "channel": {"number": "108",
                    "name": "BBC One,
                    "quality": "hd"}
    }

### Get recordings

GET `/recordings`

Returns a details of the recordings currently stored on the device.

Sample response as follows:

    {
        "timestamp": {"07/12/2017 20:28"},
        "recordings": {
            "0": {
                "folderName": "Marvel's Inhumans",
                "type": "tv"
                "items": {
                    "0": {
                        "episodeTitle": "Divide -- And Conquer",
                        "episodeNumber": {
                            "series": "01",
                            "episode": "03"
                        },
                        "channel": {
                            "name: "Sky1"
                        },
                        "description": "The Inhumans desperately search for each other in the wake of Maximus' coup. They must learn who they can trust on Earth.",
                        "recordingDate": "08-11-2017",
                        "mpaaRating": "",
                    },
                    "1": {...},
                    ...
            },
            "1": {...},
            ...
        }
    }

### Enter pin

POST `/enterpin`

Commands the service to enter the pin number to the device, returning a HTTP status code in response.

No payload is required for this resource.

# Consumed APIs

### Sending commands

_TODO_

### Recordings

#### Requesting from the TiVo device

_TODO_

#### Returned data from the TiVo device

Schema for data returned when retrieving recorded shows from TiVo devices:

    <?xml version="1.0" encoding="utf-8"?>
    <TiVoContainer xmlns="http://www.tivo.com/developer/calypso-protocol-1.6/">
        <Details>
            <ContentType>x-tivo-container/tivo-videos</ContentType>
            <SourceFormat>x-tivo-container/tivo-dvr</SourceFormat>
            <Title>Now Playing</Title>
            <LastChangeDate>0x577D7A25</LastChangeDate>
            <TotalItems>18</TotalItems>
            <UniqueId>/NowPlaying</UniqueId>
        </Details>
        <SortOrder>Type,CaptureDate</SortOrder>
        <GlobalSort>Yes</GlobalSort>
        <ItemStart>0</ItemStart>
        <ItemCount>16</ItemCount>
        <Item>
            <Details>
                <ContentType>video/x-tivo-raw-tts</ContentType>
                <SourceFormat>video/x-tivo-raw-tts</SourceFormat>
                <Title>24 Hours in A&amp;E</Title>
                <CopyProtected>Yes</CopyProtected>
                <SourceSize>4729077760</SourceSize>
                <Duration>3899000</Duration>
                <CaptureDate>0x577D6302</CaptureDate>
                <ShowingDuration>3600000</ShowingDuration>
                <StartPadding>60000</StartPadding>
                <EndPadding>240000</EndPadding>
                <ShowingStartTime>0x577D6340</ShowingStartTime>
                <Description>Cyclist Athar, who's 22, is rushed to St George's...</Description>
                <SourceChannel>142</SourceChannel>
                <SourceStation>4 HD</SourceStation>
                <HighDefinition>Yes</HighDefinition>
                <ProgramId>EP014129450131</ProgramId>
                <SeriesId>SH01412945</SeriesId>
                <StreamingPermission>Yes</StreamingPermission>
                <ShowingBits>20996</ShowingBits>
                <SourceType>2</SourceType>
                <IdGuideSource>50716</IdGuideSource>
            </Details>
            <Links>
                <Content>
                    <Url>http://192.168.0.x:80/download/24%20Hours%20in%20A%26E.TiVo?Container=%2FNowPlaying&amp;id=1360</Url>
                    <ContentType>video/x-tivo-raw-tts</ContentType>
                    <Available>No</Available>
                </Content>
                <CustomIcon>
                    <Url>urn:tivo:image:save-until-i-delete-recording</Url>
                    <ContentType>image/*</ContentType>
                    <AcceptsParams>No</AcceptsParams>
                </CustomIcon>
                <TiVoVideoDetails>
                    <Url>https://192.168.0.x:443/TiVoVideoDetails?id=1360</Url>
                    <ContentType>text/xml</ContentType>
                    <AcceptsParams>No</AcceptsParams>
                </TiVoVideoDetails>
            </Links>
        </Item>
        <Item>
            etc.
        </Item>
    </TiVoContainer>

# Development and Deployment

See the project's master [Development and Deployment](Development-and-Deployment) page for further information.

### Parameters

The following parameters are required to build the service, and should be passed through from the Jenkins pipeline:

* `githubUrl` - String Parameter: GitHub URL for checking out project
* `appName` - String Parameter: Name of application for Docker image and container
* `deploymentServer` - String Parameter: Server to deploy the Docker container
* `deploymentUsername` - String Parameter: Username for the server the Docker container will be deployed to (used for ssh/scp)
* `portApplication` - String Parameter: Port number used by application to expose APIs on
* `fileConfig` - String Parameter: Location of config file on host device
* `folderLog` - String Parameter: Location of log directory on host device