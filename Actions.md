_(Code examples comming soon)_

# Actions
  Actions are the libraries way
  of inputting a Event based
  Action into Buttons.

## Actions
 * **Clear Chat Action:**
   Clears the Chat of the Player that it was activated on. 
`ClearChatAction clearChatAction = ClearChatAction.create();`

 * **Command Action:**
   Can execute a command as Console or the player that the Action was activated on. Also has support to execute as operator.



* **Sound Action:**
  Plays a sound for the player it was activated on.

## Input Actions:
Input Actions are intended to be used to take text/number input from users. Every Input Action takes a _onResponse_ Lambada expression (Funktion in a variable). Input Actions that can have male formed Input Like Numbers have the Option to be retryed.

 * **String Input Action:**
   String Input Actions take in 
 a onResponse variable that
   is triggered when the users
   response is recieved.
 * **Number Input Actions:**
   Number Input Actions
   include *Int Input Action*,
   *Float Input Action* and
   *Double Input Action*.
   These three basicly do the
   same thing but just Return
   their respective data type.