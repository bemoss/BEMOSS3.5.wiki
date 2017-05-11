[WiKiHome](https://github.com/bemoss/BEMOSS3.5/wiki) | [**Installation Guide**](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Installation-Guide) | [Get Started](https://github.com/bemoss/BEMOSS3.5/wiki/Get-Started) | [Developer Resources](https://github.com/bemoss/BEMOSS3.5/wiki/Developer-Resources) | [BEMOSS&trade; Team](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Team)

-------------------------------------

# **Set up a Weather Service** #

Please follow the steps below to set up a weater service for your BEMOSS&trade;.

## Step 1: Obtain a service key

Please apply for an API key on [weather underground website](https://www.wunderground.com/weather/api/)<br>

![obtain_key](https://github.com/bemoss/wiki_images/blob/master/wunderground.JPG)<br>

After the service key is obtained, please write it down and do not share with others.

## Step 2: Update the settings file

Please update the settings file located under the path of #bemoss_main_folder_path/Web_Server/django_web_server.<br>
<img src="https://github.com/bemoss/wiki_images/blob/ccf7cf039273a0e5e21331cbe46a12e4bc836b1c/djangosetting.PNG" width="600"><br>

Locate the line as highlighted in the picture below:<br>
<img src="https://github.com/bemoss/wiki_images/blob/ca168fec9aca63ded3ded25a58e812009530dff2/wunderground_key.PNG" width="600"><br>

And type in your service key on the right:<br>
```
WUNDERGROUND_KEY = 'example_service_key'
```
Save and close the file.<br>

-------------------

[ [Back to WiKiHome] ](https://github.com/bemoss/BEMOSS3.5/wiki)