[ [Back to BEMOSS Connectivity Layer] ](https://github.com/bemoss/bemoss_os/wiki/BEMOSS-Connectivity-Layer)

## **API Interface: RadioThermostat with Wi-Fi USNAP module** ##

-------------------------------------
### **API interface code** ###

* [Click here to download API interface code for RadioThermostat with Wi-Fi USNAP module](https://github.com/bemoss/bemoss_os/blob/master/DeviceAPI/classAPI/classAPI_RadioThermostat.py)
<br>
* Click [HERE](https://radiothermostat.desk.com/customer/portal/articles/1268461-where-do-i-find-information-about-the-wifi-api-) to see Radio Thermostat API documentation.

---------------------

### **Attributes** ###


This API interface supports the following attributes that can be found from the device:


```
#!python

temp            GET              current temp(deg F)
override        GET              target temp temporary override (0:disabled, 1:enabled) 
tstate          GET              HVAC operating state (0:OFF,1:HEAT,2:COOL)
fstate          GET              fan operating state (0:OFF, 1:ON)
t_type_post
time            GET    POST      Thermostat's internal time (day:int,hour:int,minute:int)
tmode           GET    POST      Thermostat operating mode (0:OFF,1:HEAT,2:COOL,3:AUTO)
t_heat          GET    POST      temporary target heat setpoint (floating point in deg F)
t_cool          GET    POST      temporary target cool setpoint (floating point in deg F)
fmode           GET    POST      fan operating mode (0:AUTO,1:AUTO/CIRCULATE,2:ON)
hold            GET    POST      target temp hold status (0:disabled, 1:enabled)
energy_led             POST      energy LED status code (0:OFF,1:Green,2:Yellow,4:Red) 
```

------------------------

### **Capabilities** ###


This API interface supports three methods: getDeviceStatus, setDeviceStatus, and identifyDevice.


The getDeviceStatus method, if called, sends a HTTP GET request to the device IP address, and receives the data from the device as a JSON format response:



```
#!python

    def getDeviceStatus(self):
        _urlData = self.get_variable("address")
        _deviceUrl = urllib2.urlopen(_urlData)
        print(" {0}Agent is querying its current status (status:{1}) please wait ...".format(self.variables.get('agent_id',None), _deviceUrl.getcode()))
        if (_deviceUrl.getcode() == 200): #200 means data is get successfully
            #currentstatus = self.getDeviceStatusJson(deviceUrl.read().decode("utf-8"))
            self.getDeviceStatusJson(_deviceUrl.read().decode("utf-8")) #convert string data to JSON object then interpret it
            self.printDeviceStatus()
        else:
            print (" Received an error from server, cannot retrieve results " + str(_deviceUrl.getcode()))
```


The getDeviceStatusJson is a supporting method that parses the JSON response from device and converts the attribute names appropriate to OS layer according to the [API between OS and Connectivity layer](https://github.com/bemoss/bemoss_os/wiki/API-OS-Connectivity).



```
#!python

    def getDeviceStatusJson(self,data):  
        # Use the json module to load the string data into a dictionary
        _theJSON = json.loads(data)
        self.set_variable('day',_theJSON["time"]["day"])   
        self.set_variable('hour',_theJSON["time"]["hour"])   
        self.set_variable('minute',_theJSON["time"]["minute"])
        self.set_variable('override',_theJSON["override"])
        self.set_variable('hold',_theJSON["hold"])
        self.set_variable('t_type_post',_theJSON["t_type_post"])
        # now we can access the contents of the JSON like any other Python object
        #1. temperature
        if _theJSON["temp"] == -1:
            pass
        else:
            self.set_variable('temperature',_theJSON["temp"])
        #2. thermostat_mode
        if _theJSON["tmode"] == 0:
            self.set_variable('thermostat_mode', "OFF")
        elif _theJSON["tmode"] == 1:
            self.set_variable('thermostat_mode', "HEAT")
            self.set_variable('heat_setpoint',_theJSON["t_heat"])
        elif _theJSON["tmode"] == 2:
            self.set_variable('thermostat_mode', "COOL")
            self.set_variable('cool_setpoint',_theJSON["t_cool"])
        elif _theJSON["tmode"] == 3:
            self.set_variable('thermostat_mode', "AUTO")
        else: 
            print("Invalid value for device thermostat_mode")
        #3. fan_mode
        if _theJSON["fmode"] == 0:
            self.set_variable('fan_mode', "AUTO")
        elif _theJSON["fmode"] == 1:
            self.set_variable('fan_mode', "CIRCULATE")
        elif _theJSON["fmode"] == 2:
            self.set_variable('fan_mode', "ON")
        else:
            print(" Invalid value for fan_mode")
        #6. thermostat_state
        if _theJSON["tstate"] == 0:
            self.set_variable('thermostat_state', "OFF")
        elif _theJSON["tstate"] == 1:
            self.set_variable('thermostat_state', "HEAT")
        elif _theJSON["tstate"] == 2:
            self.set_variable('thermostat_state', "COOL")
        else:
            print(" Invalid value for thermostat_state")
        #7. fan_state
        if _theJSON["fstate"] == 0:
            self.set_variable('fan_state', "OFF")
        elif _theJSON["fstate"] == 1:
            self.set_variable('fan_state', "ON")
        else:
            print(" Invalid value for fan_state")
```


The setDeviceStatus method receives attributes to change in device as arguments from the OS layer in JSON format. It checks for message format validity and then converts the attribute names to the names appropriate for device. It then sends the attributes with new values as JSON format data in the POST request to device IP address. It returns back to OS 1 or 0 for 'success' or 'failure' respectively.



```
#!python

    def setDeviceStatus(self, postmsg):
        setDeviceStatusResult = True
        #Ex. postmsg = {"tmode":1,"t_heat":85})
        #Ex. postmsg = {"thermostatmode":"HEAT","heat_setpoint":85})
        #step1: parse postmsg
        _urlData = self.get_variable("address")
        #step2: send message to change status of the device
        if self.isPostmsgValid(postmsg) == True: #check if the data is valid
            _data = json.dumps(self.convertPostMsg(postmsg))
            _data = _data.encode(encoding='utf_8')
            _request = urllib2.Request(_urlData)
            _request.add_header('Content-Type','application/json')
            try:
                _f = urllib2.urlopen(_request, _data) #when include data this become a POST command
                print(" {0}Agent for {1} is changing its status with {2} please wait ...".format(self.variables.get('agent_id',None),
                                                                                             self.variables.get('model',None),
                                                                                             self.convertPostMsg(postmsg)))
            except:
                setDeviceStatusResult = False
            print(" after send a POST request: {}".format(_f.read().decode('utf-8')))
        else:
            print("The POST message is invalid, check thermostat_mode, heat_setpoint, cool_coolsetpoint setting and try again\n")
        return setDeviceStatusResult
```


Finally, the identifyDevice method, if called, sends a LED status change request to device (for yellow LED to start blinking instead of green LED). It then waits for 10 seconds and then reverts the LED status back to previous status (green LED blinking). Like setDeviceStatus, it returns boolean 1/0 for success/failure.



```
#!python

    def identifyDevice(self):
        identifyDeviceResult = False
        _data = json.dumps({'energy_led': 2})
        _data = _data.encode(encoding='utf_8')
        _request = urllib2.Request(self.get_variable('address')+"led")
        _request.add_header('Content-Type','application/json')
        try:
            _f = urllib2.urlopen(_request, _data) #when include data this become a POST command
            print(" after send a POST request: {}".format(_f.read().decode('utf-8')))
        except:
            print("ERROR: classAPI_WeMo connection failure! @ identifyDevice")
        print(" {0}Agent for {1} is identifying itself by changing LED light to yellow for 10 seconds "
              "then back to green please wait ...".format(self.variables.get('device_type', None),
                                                          self.variables.get('model', None)))
        _data = json.dumps({'energy_led': 1})
        _data = _data.encode(encoding='utf_8')
        _request = urllib2.Request(self.get_variable('address')+"led")
        _request.add_header('Content-Type','application/json')
        try:
            self.timeDelay(10)
            _f = urllib2.urlopen(_request, _data) #when include data this become a POST command
            print(" after send a POST request: {}".format(_f.read().decode('utf-8')))
            identifyDeviceResult = True
        except:
            print("ERROR: classAPI_RadioThermostat connection failure! @ identifyDevice")
        return identifyDeviceResult
```

----------------------


[ [Back to BEMOSS Connectivity Layer] ](https://github.com/bemoss/bemoss_os/wiki/BEMOSS-Connectivity-Layer) 