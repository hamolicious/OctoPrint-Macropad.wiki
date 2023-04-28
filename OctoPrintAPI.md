# 🐙 OctoPrint API
OctoPrint has an API documentation [here](https://docs.octoprint.org/en/master/api/index.html) but not everything is documented, if you want to create custom commands, especially if you are using plugins, you will need to get the API calls yourself... this is actually really easy.

## ☂️ Open OctoPrint
Navigate to your OctoPrint instance and decide on what you want your action to do, in my case and for the purposes of this guide, we will be finding the API calls for the [OctoPrint GPIO Control](https://github.com/catgiggle/OctoPrint-GpioControl) plugin.
At the bottom of the left side panel, you can see the button that we want to externalise to the macro pad

![gpio-screenshot](https://i.ibb.co/bBSCGCd/image.png)

## ⚡ Dev Tools
Open up your devtools and navigate to the "Network" tab

![dev-tools-screenshot](https://i.ibb.co/WW3h3Tb/image.png)

Hit the record button (if not already pressed) and select "Fetch/XHR".

![required-buttons-screenshot](https://i.ibb.co/bBLMvsn/image.png)

Now press/perform the action that you decided on. What you should see one or more requests pop up, in my case, there are 2.

![requests-screenshot](https://i.ibb.co/H2zDtn7/image.png)

Clicking on one of the requests you can see some useful information, we only really care about 3 things
1. Request URL
2. Request Method
3. Payload

Note down both the URL and request method and go to the "Payload" tab

![points-of-interest](https://i.ibb.co/2c1WLRn/image.png)

This is the data that was sent to OctoPrint to perform the action.

![payload](https://i.ibb.co/9yMZk55/image.png)

## ⌨️ Code
Now that you have everything you need, coding this action is really simple, *(see [Actions](https://github.com/hamolicious/OctoPrint-Macropad/wiki/Actions))*.
```python
self.url = '/api/plugin/gpiocontrol'
self.body = {
	'id': 0,
	'command': 'turnGpioOn',
}
```

