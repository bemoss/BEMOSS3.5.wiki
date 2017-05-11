[WiKiHome](https://github.com/bemoss/BEMOSS3.5/wiki) | [**Installation Guide**](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Installation-Guide) | [Get Started](https://github.com/bemoss/BEMOSS3.5/wiki/Get-Started) | [Developer Resources](https://github.com/bemoss/BEMOSS3.5/wiki/Developer-Resources) | [BEMOSS&trade; Team](https://github.com/bemoss/BEMOSS3.5/wiki/BEMOSS-Team)

-------------------------------------

# **Configure Email Notification** #

In order to enable Email and SMS notifications, an valid **Gmail address** is needed.

The user can add email credentials by going to "settings.py" under the BEMOSS&trade; main folder, then navigate to the NOTIFICATION section under the settings.py file, and then change the values described below:

*  **fromaddr**:  replace 'Your Email' with your valid Gmail address 
*  **username**:  replace 'Your Email' with your valid Gmail address
*  **password**:  replace 'Your Password' with your valid email account password

Email settings for notifications is shown below.

![](https://github.com/bemoss/wiki_images/blob/master/Notification.png)

**NOTE1:** In order to make the SMS working, a valid **Gmail address** needs to be provided.

**NOTE2:**
In the case that you don't receive an email or sms notification from the email that you use as the BEMOSS&trade; sender (the one that you provide previously), please perform the following steps to enable external app (BEMOSS&trade;) to access your Gmail account.

**Step1: Enable 2-factor authentication for your Gmail account**

  *Step1.1*: go to https://myaccount.google.com/u/2/security. Now if your 2-Step Verification is 'Off', click at the icon

![](https://github.com/bemoss/wiki_images/blob/master/2step%20verification.png)

   *Step1.2*: click Start setup

![](https://github.com/bemoss/wiki_images/blob/master/startsetup.png)

  *Step1.3*: enter your phone number

![](https://github.com/bemoss/wiki_images/blob/master/phonenumber.png)

  *Step1.4*: enter verification code you received from sms

![](https://github.com/bemoss/wiki_images/blob/master/verificationcode.png)

  *Step1.5*: You can check 'trust this computer' so that if you lose your phone, you might be able to access your account from a trusted computer without needing a code.

![](https://github.com/bemoss/wiki_images/blob/master/verification%20codes%20on%20this%20computer.png)

 *Step1.6*: Confirm 2-step verification

![](https://github.com/bemoss/wiki_images/blob/master/2-step%20verification.png)

**Step2: Create your app password and use instead of your Gmail password in settings.py file**

*Step2.1*: click manage application-specific passwords

![](https://github.com/bemoss/wiki_images/blob/master/app-specific%20password.png)

*Step2.2*: select app as 'Mail' and device as 'others'

![](https://github.com/bemoss/wiki_images/blob/master/app%20passwords%20generate.png)

*Step2.3*: generate app password that allow 2-step verification users to access their Gmail account given app name as 'BEMOSS'

![](https://github.com/bemoss/wiki_images/blob/master/app%20pass%20gen.png)

*Step2.4*: save your app password and enter then navigate to the NOTIFICATION section under the settings.py file, and then change the value of your password to be the value of app password obtained from this step:

*  **password**:  replace '**Your APP Password**' with your valid email account password

![](https://github.com/bemoss/wiki_images/blob/master/app%20pass.png)



-------------------------------------
[ [Back to WikiHome] ](https://github.com/bemoss/BEMOSS3.5/wiki)