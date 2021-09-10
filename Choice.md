# Choice

Choice is used to gather input from the user, perhaps to assist them in their route.
The user should reply to the prompt with their choice, the most similar option will be selected then executed. Once the executed thread is finished the current one will resume. (Hopefully 😉)

## Parameters
Title : String

Description : String

Choices : Dictionary

`Choices [Dictionary]` is a dictionary of the string name for the choice with the code as a list. Like this:
```py
{
    "kill him": [

        [
            "message",
            "he dies"
        ]
    ],
    
    "let him live": [

        [
            "message",
            "He thanks you."
        ]

    ]
}
```

## Example Usage
```py
[
    "choice",
    "You have to make a tough decision.",
    "His life lies in your hands.",
    {
        "kill him": [
    
            [
                "message",
                "he dies"
            ]
        ],
    
        "let him live": [
    
            [
                "message",
                "He thanks you."
            ]
    
        ]
    }
]
```
 