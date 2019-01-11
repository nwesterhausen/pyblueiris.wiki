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
    } ...],
    'cliplist': {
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
        } ...],
        'EXT03': [],
        'EXT02': [],
        'EXT01': []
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
        'msg': '[REDACTED IP]: Login'
    } ...],
    'sysconfig': {
        'archive': False,
        'schedule': False,
        'manrecsec': 30
    }
}
```
