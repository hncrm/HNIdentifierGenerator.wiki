## Identifier Configuration Settings
The Identifier Generator provides a flexible approach to generate unique identifier for most of the common use cases.  It supports 3 primary methods identifier generation.
1.  **Sequential** - this method generates a sequential auto number based on set of configurations which enable resetting of the auto number based on the current month, year or financial year.  
1.  **Random Numeric** - this method generates a random number based on a provided minimum and maximum value range.
1.  **Random Alpha-Numeric** - this method generates a random alpha numeric identifier.


### Common Settings to all three generation modes
Attribute Name | Description
-------------- | -----------
**Name** | The unique name of the Identifier config item
**Type** | The type of Identifier generation method to use.  The current supported types are <br /> **Sequential** <br/> **Random Numeric only** <br/> **Random Alpha Numeric**
**Prefix** | A set of characters (up to 30 in length) to be added in front of the generated Identifier value
**Postfix** | A set of character (up to 30 in length) to be added at the end of the generated Identifier value
**Length** | The maximum length of the generated Identifier value.  This exclude the Prefix and Postfix values
**Example** | An generated example the the generated Identifier value using the provided configuration settings


### Settings specific to Sequential generation mode
Attribute Name | Description
-------------- | -----------
**Length** | The maximum length of the generated Identifier value.  It also enforces the maximum value of the auto-number.  When the value reaches maximum length it automatically resets to the default Increment value.  
**Padding Zeros** | Indicates whether '0' should be padded should the number of digits of the auto-number is less than the Length value.
**Increment** | The value to increment each time a request is made to generate the Identifier.
**Reset** | The Reset pattern to use when resetting the auto-number.  Current supported reset patterns are.  <br/> **None** - No resetting is required.  Only reset if the auto-number reaches maximum length. <br/> **Every Year** - Resets the auto-number every calendar year. <br/> **Every Month** - Resets the auto-number every calendar month. <br/> **Every Financial Year** - Resets the auto-number every financial year. 
**Reset Prefix** | The maximum length of the generated Identifier value.  This exclude the Prefix and Postfix values.
**Current Id** | The current value of auto-number.

#### Screenshot example of configuration setting to generate an identifier in Sequential mode 
![Sequential](https://github.com/hncrm/HNIdentifierGenerator/raw/master/Images/Sequential.PNG)

### Settings specific to Random Numeric generation mode
Attribute Name | Description
-------------- | -----------
**Length** | The maximum length of the generated Identifier value.  
**Padding Zeros** | Indicates whether '0' should be padded should the number of digits of the auto-number is less than the Length value.
**Minimum** | The value to increment each time a request is made to generate the Identifier.
**Maximum** | The Reset pattern to use when resetting the auto-number.  Current supported reset patterns are.  <br/> 

#### Screenshot example of configuration setting to generate an identifier in Random Numeric only mode 
![Random Number](https://github.com/hncrm/HNIdentifierGenerator/raw/master/Images/RandomNumber.PNG)

### Settings specific to Random Alph-Numeric generation mode
Attribute Name | Description
-------------- | -----------
**Length** | The maximum length of the generated Identifier value.  

#### Screenshot example of configuration setting to generate an identifier in Random Alpha-Numeric mode 
![Random](https://github.com/hncrm/HNIdentifierGenerator/raw/master/Images/Random.PNG)