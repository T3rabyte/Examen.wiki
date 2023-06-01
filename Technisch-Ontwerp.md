# General
For our  design we wanted to make an educative game that could be played in multiplayer and decided to make it in the style of a quiz. around this we built the idea of having a room with interactive monitors on which the quiz would be played along with some other extra features like the antivirus the, popup and the social media page. we also decided very quickly to use FishNet for the multiplayer.

# Quiz & mail system

## 1st version
At first we decided to make the quiz system system by making an array and having the user be able to set each question in the editor and set for each question whether they are true or false, the contents of which then get displayed in a random order.
through use we found out that having to set each question manually was a pain and that it felt a bit too basic as it didn't allow for any markup of the text.

Later when we thought of the emails system we reused the framework from the quiz system and changed it a round a bit to suit the new function.


## 2nd version
because of our findings in the initial version we decided to change it to use JSON to fetch the text we needed from separate filees put in StreamingAssets which did allow for markup and made it easier to set the true or false values since it gave a better overview of which is what.



More detail can be found in [quiz & Mail system](https://github.com/T3rabyte/Examen/wiki/quiz-&-Mail-system)

# Lobby & MP system
This aspect of the game uses Fishnet, we chose fishnet because it suited our needs the best. This feature took the longest to complete because of it's sheer complexity which we severely underestimated at the time we started our project, we only realised how much time it took during the second sprint which was also where we decided to change to unity relay but not stop focusing on it which was something we should have done to free up time for other aspects of the game.

![68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f313038393833353339353039383836393832322f313131303138383239383732343434323139342f657a6769662e636f6d2d766964656f2d746f2d6769665f](https://github.com/T3rabyte/Examen/assets/58071327/090ee396-cdac-4e11-afe8-4afeabe6041a)
![68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f313038393833353339353039383836393832322f313131303138303530363532353531393931322f657a6769662e636f6d2d766964656f2d746f2d6769665f](https://github.com/T3rabyte/Examen/assets/58071327/46230ac9-c760-443a-813d-61637edb75f2)
![68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f313038393833353339353039383836393832322f313131303137393634353834353935303437342f657a6769662e636f6d2d766964656f2d746f2d6769662e](https://github.com/T3rabyte/Examen/assets/58071327/bc572847-5983-447d-b141-d40e8b6f59b8)

