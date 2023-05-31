# NOT FINISHED!!!!!!!!!!!!!!!




# 🗂General
For our  design we wanted to make an educative game that could be played in multiplayer and decided to make it in the style of a quiz. around this we built the idea of having a room with interactive monitors on which the quiz would be played along with some other extra features like the antivirus the, popup and the social media page. we also decided very quickly to use FishNet for the multiplayer.

# 📂Quiz & mail system

##📄1st version
At first we decided to make the quiz system system by making an array and having the user be able to set each question in the editor and set for each question whether they are true or false, the contents of which then get displayed in a random order.
through use we found out that having to set each question manually was a pain and that it felt a bit too basic as it didn't allow for any markup of the text.

Later when we thought of the emails system we reused the framework from the quiz system and changed it a round a bit to suit the new function.


## 📄2nd version
because of our findings in the initial version we decided to change it to use JSON to fetch the text we needed from separate filees put in StreamingAssets which did allow for markup and made it easier to set the true or false values since it gave a better overview of which is what.



More detail can be found in [quiz & Mail system](https://github.com/T3rabyte/Examen/wiki/quiz-&-Mail-system)

# 📂Lobby & MP system
This aspect of the game uses Fishnet, we chose fishnet because it suited our needs the best. This feature took the longest to complete because of it's sheer complexity which we severely underestimated at the time we started our project, we only realised how much time it took near the end of the second sprint which was also where we decided to stop focusing on it but not drop it which was one of our big mistakes which resulted in lack of manpower that impacted the quality of the final version. Currently it is used for the main menu and selecting each team and making the rooms, although it is completed because of the time it took we had no time to implement any gameplay for the other team.

![image](https://github.com/T3rabyte/Examen/assets/58071327/3c5211d8-22c4-4140-84b6-d462c7bb38f6)
![image](https://github.com/T3rabyte/Examen/assets/58071327/f75fb5ef-ad0c-4064-b659-e63fff647b91)
![image](https://github.com/T3rabyte/Examen/assets/58071327/af822e86-c1ff-4634-8b87-ddf18323cfdb)
