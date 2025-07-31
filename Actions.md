# Actions
  Actions are the libraries way of inputting a Event based Action into Buttons.

## Actions
 * **Clear Chat Action:**
   Clears the Chat of the Player that it was activated on.

   ```ruby
   ClearChatAction clearChatAction = ClearChatAction.create();
   ```

 * **Custom Action:**
   Custom Action can execute any Java code you supply
   ```ruby
   CustomAction customAction = CustomAction.create(p -> {
        p.sendMessage("Counting:");
        for (int i = 1; i < 10; i++) {
            p.sendMessage("Number: " + 1);
        };
    });
   ```

 * **Message Action:**
   The Message Action just sends a message to the player. 
> [!IMPORTANT]
> If a question or clear chat action is activated after it, the message might not show
   ```ruby
    MessageAction messageAction = MessageAction.create(Component.text("Message", NamedTextColor.RED));
    MessageAction messageAction2 = MessageAction.create().message(Component.text("Other Message", NamedTextColor.GREEN));
   ```
 * **Number Action:**
   The Number Action operates on a outside variable. It can do basic Math operations. It also can be clamped to a value range if needed.
   ```ruby
   int number = 1;
    NumberAction<Integer> numberAction = NumberAction.create(Integer.class)
            .actionType(NumberActionOperations.DIVIDE)
            .clamp(Clamp.create(Integer.class)
                    .lower(true, -10)
                    .upper(true, 10)
            ).number(number)
            .operatorNumber(1)
            .operation(newNumber -> number = newNumber);
   ```
 * **Question Action:**
   The Question Action shows a question to the player.
   ```ruby
   GenericQuestion question = GenericQuestion.create(); 
    QuestionAction questionAction = QuestionAction.create(question);
   ```

 * **Command Action:**
   Can execute a command as Console or the player that the Action was activated on. Also has support to execute as operator.
   
   Simplest option:
    ```ruby
   CommandAction commandAction = CommandAction.create("/tp @s ~ ~1 ~");
   ```

   Run command as operator:
   ```ruby
    CommandAction commandAction1 = CommandAction.create()
           .command("/tp @s ~1 ~ ~")
           .asOP(true);
   ```

   Run command as Console:
   ```ruby
   CommandAction consoleCommandAction = CommandAction.create("/say Hi, I am the server!")
              .asConsole(true);
   ```

* **Sound Action:**
   Plays a sound for the player it was activated on.
   ```ruby
   SoundAction soundAction = SoundAction.create(Sound.ENTITY_ARROW_HIT_PLAYER, 1, 2, SoundCategory.MASTER);
   ```

## Input Actions:
Input Actions are intended to be used to take text/number input from users. Every Input Action takes a _onResponse_ Lambada expression (Funktion in a variable). Input Actions that can have male formed Input Like Numbers have the Option to be retryed.



 * **String Input Action:**
   String Input Actions take in a onResponse variable thatis triggered when the users response is recieved.
   
   ```ruby
   StringInputAction stringInputAction = StringInputAction.create()
            .prompt(Component.text("Please enter some text!"))
            .onResponse(player -> message -> player.sendMessage("You sent: " + message))
            .addCancelAction(MessageAction.create("Cancelled"));

   ```
 * **String With Rules Action:**
   String With Rules Action is the same as String Input Action it just has the option to define regex rules that have to be followed
   ```ruby
   String ruleRegex = "(Cat|Dog|Hamster|Fish)";
    StringWithRulesInputAction stringWithRulesInputAction = StringWithRulesInputAction.create()
            .prompt(Component.text("Please enter some text!"))
            .onResponse(player -> message -> player.sendMessage("You sent: " + message))
            .reTry(true)
            .addReTryAction(CustomAction.create(player -> reTryStringWithRulesAction(player)))
            .addSuccessAction(MessageAction.create("Success!"))
            .regexRule(ruleRegex);

    void reTryStringWithRulesAction(Player player) {
        stringWithRulesInputAction.run(player);
    }
   ```

 * **Number Input Actions:**
   Number Input Actions include *Int Input Action*, *Float Input Action* and *Double Input Action*. 
   These three basicly do the same thing but just Return their respective data type.
   
   ```ruby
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
   ```
 * **Location Input Action:**
   Location Input Action is a action that asks the user to input a location. It can handle **World** (not validated), **Position** and **Rotation**
   ```ruby
   LocationInputAction locationInputAction = LocationInputAction.create()
            .prompt(Component.text("Please enter a location!"))
            .onResponse(player -> loc -> player.sendMessage(
                    Component.text("You sent: ")
                            .append(Component.text(loc.getWorld() + " ", NamedTextColor.YELLOW))
                            .append(Component.text(loc.x() + " ", NamedTextColor.RED))
                            .append(Component.text(loc.y() + " ", NamedTextColor.GREEN))
                            .append(Component.text(loc.z() + " ", NamedTextColor.BLUE))
                            .append(Component.text(loc.getPitch() + " ", NamedTextColor.RED))
                            .append(Component.text(loc.getYaw(), NamedTextColor.GREEN))))
            .addCancelAction(MessageAction.create("Cancelled"))
            .addSuccessAction(MessageAction.create("Success!"))
            .reTry(true)
            .addReTryAction(CustomAction.create(p -> reTryLocationInputAction(p)));

    void reTryLocationInputAction(Player player) {
        locationInputAction.run(player);
    }
   ```


