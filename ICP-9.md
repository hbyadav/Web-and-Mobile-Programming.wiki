# Mobile ICP 9
### main Screen
This is the main screen of the Pizza order app. Orform initial and filled are in screen shots.

![home](https://github.com/hbyadav/Web-and-Mobile-Programming/blob/master/ICP-9/Documents/mainScreen_1.png)
<br/>
## Order Form - Initial

![formFilled](https://github.com/hbyadav/Web-and-Mobile-Programming/blob/master/ICP-9/Documents/mainScreen_2.png)
<br/>
## Order Form - Filled　　　　　　　　　　
<br/>
## Summary
The order summary form is populated with the information entered on the order form screen.

![summaryUI](https://github.com/hbyadav/Web-and-Mobile-Programming/blob/master/ICP-9/Documents/summaryScreen.png)
<br/>
## Order Summary

## Order Email
Once the User hit the order button, it will send a email confirmation.

![gmail](https://github.com/hbyadav/Web-and-Mobile-Programming/blob/master/ICP-9/Documents/orderConfirmationEmailScreen.png)
<br/>App Email Created

## Code
### Order Form
The main activity of the application is the order form. The XML file is pretty straightforward. There are a few _textViews _and _editTextViews _for user prompts and input. There also four _checkboxes_, one for each topping choice. I used a linear layout with horizontal orientation to position the Order and Summary buttons next to each other. Each button triggers the corresponding button using the _onClick_ method.

![buttonLayout](https://user-images.githubusercontent.com/39749061/87111049-14b65800-c22e-11ea-8d0f-260534ed7fb9.PNG)

**Linear Layout for Buttons**


The .java file for the Order Form is more complicated. First, I used the _SharedPreferences_ object to load the most recent state to the form. This is what keeps the user's choices/input when the screen is revisited after using a different activity. When the activity is created, each XML element is retrieved and its value is set by the appropriate value in the _preferences_ object. Then, before each _intent_ call to start a new activity, the preferences are updated to reflect the most current data. 


![loadPreferences](https://user-images.githubusercontent.com/39749061/87111052-14b65800-c22e-11ea-8453-1023a2110d61.PNG)

**Load Preferences**

　

![savePreferences](https://user-images.githubusercontent.com/39749061/87111055-154eee80-c22e-11ea-9619-fd6041e5b864.PNG)

**Save Preferences**
　

　

![loadSummary](https://user-images.githubusercontent.com/39749061/87111054-154eee80-c22e-11ea-9eaa-faa82fcba548.PNG)

**Loading the Summary Intent** - _(note the savePreferences() call before the activity is started)_

　


The __calculatePrice_ function charges a base price of $7.00 for each pizza, and each extra topping costs $1.00. The function calculates the number of extra toppings, charges the appropriate fee, and adds that to the base price. This per-pizza price is then multiplied by the number of pizzas ordered.

![calcPrice](https://user-images.githubusercontent.com/39749061/87111050-14b65800-c22e-11ea-8f4d-82816fd3072c.PNG)

**Calculate Order Total Function**

### Order Summary
The Order Summary screen is passed "extra" information when the intent is called from the main activity (via clicking the Summary button). This information is retrieved via _getIntent_ when the summary activity is created. This extra information is a string containing the concatenated order summary information from the Order Form. This is displayed in an initially empty _textView_. 

![getInstance](https://user-images.githubusercontent.com/39749061/87111051-14b65800-c22e-11ea-9c8d-e479589f4202.PNG)
![blackText](https://user-images.githubusercontent.com/39749061/87111048-141dc180-c22e-11ea-9199-8f283591d343.PNG)

**Capturing Extra Information  　　　　　　　　　　　　　　　　　　Added to Empty TextView**

### Email
The _sendEmail_ function is called when the Order button is used. This creates an intent that prompts the user to select an email application. The subject, recipient, and body are populated according to the user's input. 

![Sendemail](https://user-images.githubusercontent.com/39749061/87111056-154eee80-c22e-11ea-9bea-0dc4e57f5287.PNG)

**Email Function** - _(note the savePreferences() call before the activity is started)_
