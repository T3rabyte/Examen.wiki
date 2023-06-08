# general
This system is the basis for our core game mechanics. We decided on a quiz style game because it's simple to understand but can still educate the player and test their knowledge about a specific subject which is exactly what Gemeente Amsterdam(municipality of Amsterdam) wanted.

# Quiz system
After deciding to make a quiz style game I started doing research on how to achieve this, i quickly found a tutorial that would give me the framework I needed.

For the quiz system i made an array that would contain all of the questions, i also made a list that would contain questions that had not been answered yet to prevent duplicate questions from being picked.

```cs

public Question[] questions;
    private static List<Question> unansweredQuestions;
```



then when the game starts i check if the list of unanswered questions is empty or not and fill it with the contents of the questions array if it is empty. Once this has been done i get the game to pick a random question from the list we just filled. when a question is being picked we also check if the chosen question is true or not and we also check for the corresponding explanation the game will display if the player answers incorrectly. we also set the text behind each button to correct or wrong depending on which answer is correct and which one isn't.

![image](https://github.com/T3rabyte/Examen/assets/58071327/1bae5cb7-c52a-4f48-91b9-2bc0cdd8b4ca)


```cs

 if (unansweredQuestions == null || unansweredQuestions.Count == 0)
        {
            unansweredQuestions = questions.ToList<Question>();
        }

SetCurrentQuestion();


void SetCurrentQuestion()
    {
        int randomQuestionIndex = UnityEngine.Random.Range(0, unansweredQuestions.Count-1);
        currentQuestion = unansweredQuestions[randomQuestionIndex];

        

        foreach (Question question in questions)
        {
            string fact = question.fact;
            bool istrue = question.isTrue;

            // Use the values as needed
            // ...
        }
        
        factText.text = currentQuestion.fact;
        explanationText.text = currentQuestion.explanation;

        unansweredQuestions.RemoveAt(randomQuestionIndex);

        if (currentQuestion.isTrue)
        {
            trueAnswerText.text = "CORRECT!";
            falseAnswerText.text = "WRONG!";
            

        }else
        {
            trueAnswerText.text = "WRONG!";
            falseAnswerText.text = "CORRECT!";
            
        }

    }

```




# polish