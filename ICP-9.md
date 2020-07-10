# Mobile ICP 9
## User Interface
### Order Form
I adjusted to fonts and colors to make the app a little more presentable and "feel like" a pizza ordering app. I added titles and descriptions to each section to let user know what to do on each. On the home page, the user can enter their name, email, topping choices, and quantity. From there, they can choose to view an order summary or submit their order with an email receipt. 

![home](https://user-images.githubusercontent.com/39749061/87112033-7d063900-c230-11ea-8258-326337f115ae.PNG)
![formFilled](https://user-images.githubusercontent.com/39749061/87112027-78da1b80-c230-11ea-8434-3f7d51939056.PNG)

**Order Form - Initial 　　　　　　　　　　　　　　　　　　　　　Order Form - Filled**

### Summary
The order summary form is populated with the information entered on the order form screen (in a slightly different format). The user can then choose to back to the order form. It is worth noting here that the information is saved before switching from the order form activity in order to re-populate the form with current information (so the user does not have to re-enter it). 

![summaryUI](https://user-images.githubusercontent.com/39749061/87112044-7f689300-c230-11ea-911e-1d69fc038113.PNG)

**Order Summary**

### Order Email
Once the user is satisfied with their order, they can tap the Order button to send a confirmation email. Here, a prompt opens to ask the user to choose an email app. After choosing, a new email is formed with the proper subject, recipient, and body (order summary). 

![chooseMail](https://user-images.githubusercontent.com/39749061/87112050-81325680-c230-11ea-8486-54c5847251ab.PNG)
![gmail](https://user-images.githubusercontent.com/39749061/87112029-7b3c7580-c230-11ea-90ce-c279156baa0e.PNG)

**Choose Mail 　　　　　　　　　　　　　　　　　　　　App Email Created**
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
