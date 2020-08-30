Not all of methods from official Yeelight API are supported. If you need method that is not on the list to be part of the package, please create [github issue](https://github.com/faustyn-p/yeelight-service/issues), or you can use [sendCommand](/faustyn-p/yeelight-service/wiki/methods#sendcommand) method described below.

### setName
Set name of the device. Only parameter is new name of the device. Method returns Promise with status code and error (if occured).

```typescript
@param {string} name
@returns {Promise<IYeelightMethodResponse>}
device.setName(name);
```

### setPower
Turn on or off the device. Only required parameter is new state of the device. Method returns Promise with status code and error (if occured). See also [togglePower](#togglePower).
Effect and duration are optional properties. By default duration is set to `1000`ms and effect is set to `smooth`.

```typescript
@param {YeelightPowerState} power
@param {YeelightEffect} effect
@param {number} duration
@returns {Promise<IYeelightMethodResponse>}
device.setPower(power, effect, duration);
```

### setColorTemperature
Set color temperature of the device. Only required parameter is new color temperature - defined in Kelvin degrees in the range from 2700 to 6500. Method returns Promise with status code and error (if occured).
Effect and duration are optional properties. By default duration is set to `1000`ms and effect is set to `smooth`.

```typescript
@param {number} colorTemperature
@param {YeelightEffect} effect
@param {number} duration
@returns {Promise<IYeelightMethodResponse>}

device.setColorTemperature(colorTemperature, effect, duration);
```


### setRgb
Set RGB color of the device. Only required parameter is new RGB color. It can be hex value (like "#FFFFFF"), number (16777215) or array of numbers ([255, 255, 255]). Method returns Promise with status code and error (if occured).
Effect and duration are optional properties. By default duration is set to `1000`ms and effect is set to `smooth`.

```typescript
@param {string | number | number[]} rgb
@param {YeelightEffect} effect
@param {number} duration
@returns {Promise<IYeelightMethodResponse>}

device.setRgb(rgb, effect, duration);
```


### setHsv
Set hue and saturation of the device. Required parameters are hue (in range from 0 to 359 degree) and saturation (in percent in range from 0 to 100). Method returns Promise with status code and error (if occured).
Effect and duration are optional properties. By default duration is set to `1000`ms and effect is set to `smooth`.

```typescript
@param {number} hue
@param {number} saturation
@param {YeelightEffect} effect
@param {number} duration
@returns {Promise<IYeelightMethodResponse>}

device.setHsv(hue, saturation, effect, duration);
```


### setBrightness
Set brightness of the device. Only required parameter is brightness (in percent in range from 0 to 100). Method returns Promise with status code and error (if occured).
Effect and duration are optional properties. By default duration is set to `1000`ms and effect is set to `smooth`.

```typescript
@param {number} brightness
@param {YeelightEffect} effect
@param {number} duration
@returns {Promise<IYeelightMethodResponse>}

device.setBrightness(brightness, effect, duration);
```


### setAsDefault
Set current device state as default state. Method returns Promise with status code and error (if occured).
>This method is used to save current state of smart LED in persistent memory. So if user powers off and then powers on the smart LED again (hard power reset), the smart LED will show last saved state.

```typescript
@returns {Promise<IYeelightMethodResponse>}

device.setAsDefault();
```


### togglePower
Toggle current device power state. Method returns Promise with status code and error (if occured). See also [setPower](#setPower).

```typescript
@returns {Promise<IYeelightMethodResponse>}

device.togglePower();
```


### adjustBrightness
Adjust brightness of the device. Only required parameter is difference between current state and new state (in percent in range from -100 to 100). Method returns Promise with status code and error (if occured).
Effect and duration are optional properties. By default duration is set to `1000`ms and effect is set to `smooth`.

```typescript
@param {number} difference
@param {YeelightEffect} effect
@param {number} duration
@returns {Promise<IYeelightMethodResponse>}

device.adjustBrightness(difference, effect, duration);
```


### adjustTemperature
Adjust color temperature of the device. Only required parameter is difference between current state and new state (in percent in range from -100 to 100). Method returns Promise with status code and error (if occured).
Effect and duration are optional properties. By default duration is set to `1000`ms and effect is set to `smooth`.

```typescript
@param {number} difference
@param {YeelightEffect} effect
@param {number} duration
@returns {Promise<IYeelightMethodResponse>}

device.adjustTemperature(difference, effect, duration);
```


### adjustColor
Adjust color of the device. Only required parameter is difference between current state and new state (in percent in range from -100 to 100). Method returns Promise with status code and error (if occured).
Effect and duration are optional properties. By default duration is set to `1000`ms and effect is set to `smooth`.

```typescript
@param {number} difference
@param {YeelightEffect} effect
@param {number} duration
@returns {Promise<IYeelightMethodResponse>}

device.adjustColor(difference, effect, duration);
```


### sendCommand
If you need to use method from [Yeelight API](https://www.yeelight.com/download/Yeelight_Inter-Operation_Spec.pdf), that is not included in the package, you can use `sendCommand` method. Method returns Promise with status code and error (if occured).
Only parameter is `command`, which is object that contain operation ID, called method and method params.

```typescript
@param { id: number; method: string; params: TYeelightParams; } command
@returns {Promise<IYeelightMethodResponse>}

device.sendCommand(command);
```