_(Code examples comming soon)_

# Actions
  Actions are the libraries way of inputting a Event based Action into Buttons.

## Actions
 * **Clear Chat Action:**
   Clears the Chat of the Player that it was activated on.
`
ClearChatAction clearChatAction = ClearChatAction.create();
`

 * **Command Action:**
   Can execute a command as Console or the player that the Action was activated on. Also has support to execute as operator.
`
    CommandAction commandAction = CommandAction.create("/tp @s ~ ~1 ~");
    CommandAction commandAction1 = CommandAction.create()
            .command("/tp @s ~1 ~ ~")
            .asOP(true);
    CommandAction consoleCommandAction = CommandAction.create("/say Hi, I am the server!")
            .asConsole(true);

`


* **Sound Action:**
  Plays a sound for the player it was activated on.

## Input Actions:
Input Actions are intended to be used to take text/number input from users. Every Input Action takes a _onResponse_ Lambada expression (Funktion in a variable). Input Actions that can have male formed Input Like Numbers have the Option to be retryed.
`
    SoundAction soundAction = SoundAction.create(Sound.ENTITY_ARROW_HIT_PLAYER, 1, 2, SoundCategory.MASTER);
`

 * **String Input Action:**
   String Input Actions take in a onResponse variable thatis triggered when the users response is recieved.
`
    StringInputAction stringInputAction = StringInputAction.create()
            .prompt(Component.text("Please enter some text!"))
            .onResponse(player -> message -> player.sendMessage("You sent: " + message))
            .addCancelAction(MessageAction.create("Cancelled"));
`

 * **Number Input Actions:**
   Number Input Actions include *Int Input Action*, *Float Input Action* and *Double Input Action*. 
   These three basicly do the same thing but just Return their respective data type.
`
IntInputAction intInputAction = IntInputAction.create()
            .prompt(Component.text("Please enter a number!"))
            .onResponse(player -> number -> player.sendMessage("Your number is: " + number))
            .addCancelAction(MessageAction.create("Cancelled"))
            .reTry(true)
            .addReTryAction(CustomAction.create(p -> reTryIntInputAction(p)))
            .addSuccessAction(MessageAction.create("Success!"));

    void reTryIntInputAction(Player player) {
        intInputAction.run(player);
    }
`

