
## 🔩 Step 1
Use 2 to 4 M3x6 bolts to attach the Raspberry Pi Zero to the bottom.

![visual-example](https://i.ibb.co/DQYzqX6/image.png)

## 🔥 Step 2
Heat-insert 7 M3x6 brass inserts into each of the holes provided

*NOTE: one of the holes will not be used, figure out which way you want your body's venting holes to face and miss out the closest, bottom, leftmost hole... this is because it will not be accessible once the bottom is fitted and you would just waste 1 insert*

![visual-example](https://i.ibb.co/QfvBrr6/image.png)

## 🔩 Step 3
Attach the bottom and the body using 3 M3x8 bolts

![visual-example](https://i.ibb.co/ChX170t/image.png)

## 🔌 Step 4
Solder all of the buttons as per the diagram bellow:

![wiring-diagram](https://i.ibb.co/RzxJ58n/Untitled-Diagram-drawio.png)

## 🔌 Step 5
Solder up 2 wires on one end, add a 1x2 dupont female connector (or 2 1x1 if you used pin 6 as ground) and on the other end, you will probably need to solder up a buck converter to step down the printer's 12v circuits to 5v.
The dupont connectors will go onto any of the ground and 5V pins, if you left pin 6 empty, a 1x2 connector fits perfectly between pins 4 and 6.

## ♻️ Step 6
Putting everything through the lid is quite simple, unscrew the attached nuts on the buttons and feed them through the wire holes on the lid, do the same for all of the wires until all you have is 4 buttons on one side and everything else on the other. Now you can put the buttons in place and screw them down. For neatness sake, you can rotate the buttons such that all red wires face one way and all the separate black wires face the other.

Plug the red wires into any of the GND pins on the pi, (you may want to **not** use pin 6 as this could come in handy when we get to powering the pi). Leave the black wires for now.

## 💻 Step 7
That's basically it for the hardware side, on to the software... Clone [OctoPrint-Macropad](https://github.com/hamolicious/OctoPrint-Macropad) repo into your pi and open the `buttons/__init__.py` file.

```python
from gpiozero import Button
import actions

buttons = {
	'resume_and_home': {
		'button': Button(22), # Each button is defined with a number, this is the GPIO number for the pin that the black wire will be connected.
		'on_click': actions.Resume(), # Actions are defined for "on_click" and "on_hold" allowing 8 actions to be mapped to 4 buttons
		'on_hold': actions.Home(), # Actions can be viewed, changed or added to inside of `actions/` folder
	},
    'preheat_and_purge': { # These names don't actually matter, they are here to help you associate a button with the correct pin
		'button': Button(17),
		'on_click': actions.PreHeat(),
		'on_hold': actions.Purge(),
	},
    'light_and_x': {
		'button': Button(4),
		'on_click': actions.LightBar(),
		'on_hold': None, # Not all actions need to be filled in, set an action to `None` and nothing will happen on that event
	},
    'off_on_end_and_off': {
		'button': Button(27),
		'on_click': actions.OffOnEnd(),
		'on_hold': actions.Off(),
	},
}
```

Use this file to plug up your button's black wires.

## 🔩 Step 8
You can now add the last 4 M3x6 bolts to close up the lid and attach it to the printer.

## 💻 Step 9
Setting up the server.

### api.key
Go to OctoPrint and generate yourself an api key, in the root of the directory (next to `main.py`) add a file called `api.key` and paste the key in, don't leave a new line.

### constants.py
Open the `constants.py` file and replace the `PI_HOSTNAME` value with whatever the IP of your OctoPrint server is, mine is `http://192.168.0.75`, don't add a forward slash at the end.


## 💻 Step 10
Open `macropad.service`, if you want to know more about the commands that are to follow check out [this](https://www.thedigitalpictureframe.com/ultimate-guide-systemd-autostart-scripts-raspberry-pi/) amazing article on systemd services.

```conf
[Unit]
Description=My custom service
Requires=network.target

[Service]
Type=idle

User=pi
ExecStart=/usr/bin/python3 /home/pi/Documents/macro-pad/main.py # replace this with wherever your main.py executable is

Restart=always
RestartSec=60

[Install]
WantedBy=multi-user.target
```

Copy the file into `/etc/systemd/system/`
```bash
sudo cp macropad.service /etc/systemd/system/macropad.service
```

Change the permissions
```bash
sudo chmod 644 /etc/systemd/system/macropad.service
```

Restart the systemd daemon
```bash
sudo systemctl daemon-reload
```

Enable the code to run on boot
```bash
sudo systemctl enable macropad.service
```

Start the code
```bash
sudo systemctl start macropad.service
```

Check everything is okay
```bash
sudo systemctl status macropad.service
```

Restart your pi to make sure everything worked fine, when the code starts, it will send an LCD command through OctoPrint to the printer to let you know the pad is ready to be used.

![example-lcd-message](https://i.ibb.co/4YsqRd2/IMG20230417211517.jpg)

## ☕ Step 10
Try it out :)

### [⏭️ Next Page](https://github.com/hamolicious/OctoPrint-Macropad/wiki/Actions)
