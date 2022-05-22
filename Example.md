**Shop Form**
```
command /BedrockShop:
    trigger:
        if player is from floodgate: # Floodgate-Skript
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
        