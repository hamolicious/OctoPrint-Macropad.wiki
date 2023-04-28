
# ➕ Creating a new action
Creating actions is very quick and easy. This quick guide will take you through the proccess of creating and mapping a "Home all axis" action.

## 🍰 Create the action file
Inside of `/actions` create a new file and name it `home.py`.

![vscode-file-viewer-screenshot](https://i.ibb.co/YkTn5xd/image.png)


## ⌨️ Coding
Inside of the new file, create the code for the action, if unsure on the API calls needed, see [OctoPrint API](https://github.com/hamolicious/OctoPrint-Macropad/wiki/OctoPrintAPI).

```python
# home.py
from .base import MacroActionBase
import requests


class Home(MacroActionBase):
	def __init__(self) -> None:
		super().__init__()

		self.url = '/api/printer/printhead'
		self.body = {
			'command': 'home',
			'axes': [ 'x', 'y', 'z' ],
		}

	def activate(self) -> None: # will be called when a button is pressed
		self.post_request()
		self.log('Homing')
```
*Every action should inherit from `MacroActionBase` (see [MacroActionBase Reference](#macroactionbase-reference)).*

## 📝 Registering and Mapping

Add the new action to `/actions/__init__.py`.
```python
# /actions/__init__.py
from .light_bar import LightBar
from .preheat import PreHeat
from .off_on_end import OffOnEnd
from .resume import Resume
from .purge import Purge
from .off import Off
from .home import Home # <---
```

Now navigate to `/buttons/__init__.py`.
```python
# /buttons/__init__.py
from gpiozero import Button
import actions

buttons = {
	'resume_and_home': {
		'button': Button(22),
		'on_click': actions.Resume(),
		'on_hold': actions.Home(), # <---
	},
    'preheat_and_purge': {
		'button': Button(17),
		'on_click': actions.PreHeat(),
		'on_hold': actions.Purge(),
	},
    'light_and_x': {
		'button': Button(4),
		'on_click': actions.LightBar(),
		'on_hold': None,
	},
    'off_on_end_and_off': {
		'button': Button(27),
		'on_click': actions.OffOnEnd(),
		'on_hold': actions.Off(),
	},
}
```
Add the new action to your desired button, in the example, homing is done by long pressing the resume button.

## 🏁 Finalising
Now simply run `sudo systemctl restart macropad` and wait for the server to restart. Once done, you should be able to long press the button and see your printer home itself.

# 📜 MacroActionBase Reference
*Bellow documentation will only go over the things that you will need to know to create your own actions, internal use variables and methods are not documented here.*

## `get_current_state()`
Used to get states of state-dependent actions, for example, if you have an LED bar attached to OctoPrint, override this method and put code that needs to get the state of the LED here.

## `activate()`
Called when the action's task needs to be performed, beit via button press or event.

## `log(data:str)`
Method for actions to create logs.
### Args:
- `data` | any string of text to be logged

## `post_request(body:dict=None, headers:dict=None, url:str=None)`
Call to make a post request.
### Args:
- `body` | body of the request. If None, defaults to `self.body`
- `headers` | headers to be used with the request. If None, defaults to `self.headers`
- `url` | url of the request. If None, defaults to `self.url`

## `get_request(body:dict=None, headers:dict=None, url:str=None)`
Call to make a get request.
### Args:
- `body` | body of the request. If None, defaults to `self.body`
- `headers` | headers to be used with the request. If None, defaults to `self.headers`
- `url` | url of the request. If None, defaults to `self.url`

## `url`
The URL of the request.

## `body`
The json data to be supplied with the request
