**New**
```
create section with {_proxy}, {_form}, {_data} stored in {_handler}:
    set {_response} to parse response {_data} by {_form}
    if response {_response} is closed:
        if button id of {_response} is 0:
            send "good" to {_p}
set response handler of {_builder} to section handler {_handler}
send form {_builder} to {_p}
```


**Execute Command**
```
command /menu:
    trigger:
        if player is from floodgate:
            set {_Form} to simple form with title "Commands"
            add button display "Spawn" to form {_Form}
            add button display "Shop" to form {_Form}
            send-form {_Form} with id "command_form" to player

on click form button:
    if data "form-id" is "command_form":
        if data "button-id" is 0:
            make player execute command "spawn"
        else if data "button-id" is 1:
            make player execute command "shop"
```
**Shop Form**
```
command /BedrockShop:
    trigger:
        if player is from floodgate:
            set {_Form} to simple form with title "Shop"
            add button display "Apple - 5 gold" to form {_Form}
            add button display "Iron - 10 gold" to form {_Form}
            send-form {_Form} with id "shop_form" to player

on click form button:
    if data "form-id" is "shop_form":
        if data "button-id" is 0:
            if money of player >= 5:
                give apple to player
                remove 5 from money of player
        else if data "button-id" is 1:
            if money of player >= 10:
                give iron ingot to player
                remove 10 from money of player
                
```

Join Form
```
on join:
    if player is from floodgate:
        wait 3 ticks
        set {_F} to modal form with title "Welcome!" and buttons "Thanks" "OK"
        add content "Welcome here!" to form {_F}
        send-form {_F} with id "Welcome_Form" to player
```

Pocket UI Warn
```
on join:
    if ui profile of player is "POCKET":
        wait 1 second
        send "&cPlease use classical ui!"
```
        