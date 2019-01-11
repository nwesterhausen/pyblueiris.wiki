The BlueIris object stores the server information in its attributes property.

If you create a BlueIris object, there is some information it gets when it gets logged in:

_Some of these values the library discards and doesn't retain. The retained values are in bold._

- **system name**
- **admin**
- **ptz**
- audio
- **clips**
- streamtimelimit
- dio
- **version**
- license
- support
- user
- latitude
- longitude
- tzone
- streams
- sounds
- www_sounds
- **profiles**
- **schedules**

If you run `.update_all_information()` it will run the following JSON commands to your Blue Iris server:

- `{cmd: status}`
- `{cmd: camlist}`
- `{cmd: alertlist, camera: Index}`
- `{cmd: cliplist, camera: Index}`
- `{cmd: log}`
- `{cmd: sysconfig}`

Then your BlueIris.attributes property looks like this:

```json
{
    'name': 'Edgewood',
    'profiles': ['Inactive', 'Active', 'Work hours', 'Profile 3', 'Profile 4', 'Profile 5', 'Profile 6', 'Profile 7'],
    'iam_admin': True,
    'ptz_allowed': True,
    'clips_allowed': True,
    'schedules': ['Default'],
    'version': '4.8.4.6',
    'signal': < Signal.GREEN: 1 > ,
    'profile': 'Undefined',
    'cameras': {
        'Index': '+All cameras',
        '@Index': '+All cameras cycle',
        'EXT03': 'Back Door',
        'EXT02': 'Front Door Camera',
        'EXT01': 'Rec Room Door',
        'INT01': 'Dog Camera'
    },
    'camconfig': [{
        'optionDisplay': '+All cameras',
        'optionValue': 'Index',
        'FPS': 10.0,
        'isMotion': False,
        'isTriggered': True,
        'xsize': 2,
        'ysize': 2,
        'width': 1280,
        'height': 720,
        'audio': True,
        'group': ['EXT03', 'EXT02', 'EXT01', 'INT01'],
        'rects': [
            [0, 0, 640, 360],
            [640, 0, 1280, 360],
            [0, 360, 640, 720],
            [640, 360, 1280, 720]
        ],
        'newalerts': 0,
        'lastalert': -1,
        'alertutc': 0
    }, {
        'optionDisplay': '+All cameras cycle',
        'optionValue': '@Index',
        'type': 4,
        'FPS': 10.0,
        'color': 0,
        'ptz': False,
        'audio': True,
        'width': 1280,
        'height': 720,
        'isEnabled': True,
        'isOnline': True,
        'profile': 1,
        'pause': 0,
        'isPaused': False,
        'isRecording': False,
        'isYellow': False,
        'isNoSignal': False,
        'isAlerting': False,
        'nAlerts': 0,
        'nTriggers': 0,
        'nClips': 0,
        'nNoSignal': 0,
        'error': '',
        'isMotion': False,
        'isTriggered': True
    }, {
        'optionDisplay': 'Back Door',
        'optionValue': 'EXT03',
        'active': True,
        'FPS': 14.98,
        'color': 8151097,
        'ptz': True,
        'audio': False,
        'width': 1280,
        'height': 720,
        'newalerts': 0,
        'lastalert': 3200982,
        'alertutc': 1547211053,
        'webcast': True,
        'isEnabled': True,
        'isOnline': True,
        'hidden': False,
        'tempfull': False,
        'type': 4,
        'profile': 1,
        'lock': 0,
        'pause': 0,
        'isPaused': False,
        'isRecording': False,
        'isManRec': False,
        'ManRecElapsed': 0,
        'ManRecLimit': 0,
        'isYellow': False,
        'isMotion': False,
        'isTriggered': False,
        'isNoSignal': False,
        'isAlerting': False,
        'nAlerts': 115,
        'nTriggers': 116,
        'nClips': 2,
        'nNoSignal': 34,
        'error': ''
    }, {
        'optionDisplay': 'Front Door Camera',
        'optionValue': 'EXT02',
        'active': True,
        'FPS': 12.58,
        'color': 8151097,
        'ptz': True,
        'audio': False,
        'width': 1920,
        'height': 1080,
        'newalerts': 0,
        'lastalert': 3800742,
        'alertutc': 1547216527,
        'webcast': True,
        'isEnabled': True,
        'isOnline': True,
        'hidden': False,
        'tempfull': False,
        'type': 4,
        'profile': 1,
        'lock': 0,
        'pause': 0,
        'isPaused': False,
        'isRecording': False,
        'isManRec': False,
        'ManRecElapsed': 1752,
        'ManRecLimit': 0,
        'isYellow': False,
        'isMotion': False,
        'isTriggered': False,
        'isNoSignal': False,
        'isAlerting': False,
        'nAlerts': 57,
        'nTriggers': 58,
        'nClips': 14,
        'nNoSignal': 5,
        'error': ''
    }, {
        'optionDisplay': 'Side Door',
        'optionValue': 'EXT01',
        'active': True,
        'FPS': 11.68,
        'color': 8151097,
        'ptz': True,
        'audio': False,
        'width': 1920,
        'height': 1080,
        'newalerts': 0,
        'lastalert': 3813795,
        'alertutc': 1547216539,
        'webcast': True,
        'isEnabled': True,
        'isOnline': True,
        'hidden': False,
        'tempfull': False,
        'type': 4,
        'profile': 1,
        'lock': 0,
        'pause': 0,
        'isPaused': False,
        'isRecording': False,
        'isManRec': False,
        'ManRecElapsed': 0,
        'ManRecLimit': 0,
        'isYellow': False,
        'isMotion': False,
        'isTriggered': False,
        'isNoSignal': False,
        'isAlerting': False,
        'nAlerts': 109,
        'nTriggers': 109,
        'nClips': 11,
        'nNoSignal': 11992,
        'error': ''
    }, {
        'optionDisplay': 'Dog Camera',
        'optionValue': 'INT01',
        'active': True,
        'FPS': 11.48,
        'color': 8151097,
        'ptz': True,
        'audio': False,
        'width': 1920,
        'height': 1080,
        'newalerts': 11,
        'lastalert': 4575004,
        'alertutc': 1547220574,
        'webcast': True,
        'isEnabled': True,
        'isOnline': True,
        'hidden': False,
        'tempfull': False,
        'type': 4,
        'profile': 1,
        'lock': 0,
        'pause': 0,
        'isPaused': False,
        'isRecording': True,
        'isManRec': False,
        'ManRecElapsed': 0,
        'ManRecLimit': 0,
        'isYellow': False,
        'isMotion': False,
        'isTriggered': True,
        'isNoSignal': False,
        'isAlerting': True,
        'nAlerts': 11,
        'nTriggers': 11,
        'nClips': 0,
        'nNoSignal': 0,
        'error': ''
    }],
    'cliplist': {
        'EXT03': [{
            'camera': 'EXT03',
            'path': '@3002168.bvr',
            'offset': 0,
            'date': 1547210313,
            'color': 8151097,
            'flags': 0,
            'res': '1280x720',
            'msec': 159788,
            'filesize': '12m30s (47.8M)',
            'filetype': 'bvr H264 New'
        } ...],
        'INT01': [{
            'camera': 'INT01',
            'path': '@3002168.bvr',
            'offset': 0,
            'date': 1547210313,
            'color': 8151097,
            'flags': 0,
            'res': '1280x720',
            'msec': 159788,
            'filesize': '12m30s (47.8M)',
            'filetype': 'bvr H264 New'
        } ...]
    },
    'alertlist': {
        'EXT03': [],
        'EXT02': [],
        'EXT01': [],
        'INT01': []
    },
    'log': [{
        'date': 1547220583,
        'count': '23',
        'level': 10,
        'obj': 'hass',
        'msg': '74.112.118.99: Login'
    } ...],
    'sysconfig': {
        'archive': False,
        'schedule': False,
        'manrecsec': 30
    }
}
```
