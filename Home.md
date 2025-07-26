_(Wiki is Work in Progress)_

# **Crafters Chat Dialogs**
 Crafters Chat is a library for Paper MC plugins. (only 1.21.1 is tested)
  It adds a base implementation for making Dialogs. You can build these Dialogs with pre-made Buttons, Actions and even full Dialogs.
  Additionally it is possible to create Dialogs that sync and update for different players in real time. There also is functionality
  for editing text in chat (achieved by re-sending the entire Interface like [World Guard](https://github.com/EngineHub/WorldGuard) does).

## Features:
* **Buttons:**
  1. **Button:** A generic button, that can run any Action
  2. **Input Buttons:** (**Types:** Double, Float, Int, String(with/without regex rules), Bukkit Location)
  3. **NoButton:** The normal button, but with pre-set text of in red "[No]"
  4. **YesButton:** The normal button, but with pre-set text of in green "[Yes]"
  5. **ToggleButton:** Has on and off state. Can change text for on and off state.
  6. **SlectionButton:** Can select between list of options.

* **Actions:**
  1. **InputActions:** The Actions that correspond with the Input Buttons. They ask the user for input in the chat. Different Input Actions
