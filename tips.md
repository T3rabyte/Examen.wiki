# General
To make it easier on the player we decided to put in a phone that plays audio of a phone call in which the person called will randomly give one of 6 tips pertaining to what you have to do per time you use it. 

## Tips

```mermaid
graph TD;
    start((Player presses mouse button)) --> buttonType{What mouse button did the user press?}
    buttonType --> |Left mouse button| check{Does the object the player aims at have a collider and one of the input tags};
    check --> |No| nothing(Nothing happens);
    check --> |Yes| type{What is the tag of the object?};
    type --> |Camera| camera(Sets the camera position to the position of the camera position child of the object);
    type --> |Audio| audio(Retrieves a random audio file from the audio clip list of the object);
    audio --> playAudio(plays the chosen audio from the object chosen);
    buttonType --> |Right mouse button| checkInObject{Is the camera in a objects camera position?};
    checkInObject --> |Yes| returnCam(Returns the player camera to the player model);
    checkInObject --> |no| nothingCam(Nothing happens);
```