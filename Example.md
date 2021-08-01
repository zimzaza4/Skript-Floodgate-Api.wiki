**Shop Form**
```
command /BedrockShop:
    trigger:
        if player is from floodgate: # Floodgate-Skript
            set {_Form} to simple form with title "Shop"
            add button display "Apple - 5 gold" to {_Form}
            send-form {_Form} with id "shop_form" to player

on form button click:
    if event-data "form-id" is "shop_form":
        if event-data "button-id" is 0:
            if money of player >= 5:
                give apple to player
                remove 5 from money of player
                
```