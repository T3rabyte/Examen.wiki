# general
This system is the basis for our core game mechanics. We decided on a quiz style game because it's simple to understand but can still educate the player and test their knowledge about a specific subject which is exactly what Gemeente Amsterdam(municipality of Amsterdam) wanted.

# Quiz system
After deciding to make a quiz style game I started doing research on how to achieve this, i quickly found a tutorial that would give me the framework I needed.


## array & list
For the quiz system i made an array that would contain all of the questions, i also made a list that would contain questions that had not been answered yet to prevent duplicate questions from being picked.

```cs

public Question[] questions;
    private static List<Question> unansweredQuestions;
```


## Question, Answer & Explanation Text data
then when the game starts i check if the list of unanswered questions is empty or not and fill it with the contents of the questions array if it is empty. Once this has been done i get the game to pick a random question from the list we just filled. when a question is being picked we also check if the chosen question is true or not and we also check for the corresponding explanation the game will display if the player answers incorrectly. we also set the text behind each button to correct or wrong depending on which answer is correct and which one isn't. the content we use in the array in list is something we get from the QuestionData class which uses the Questions class which uses JSON and is talked more about in the Feedback area below.

![image](https://github.com/T3rabyte/Examen/assets/58071327/1bae5cb7-c52a-4f48-91b9-2bc0cdd8b4ca)

```cs

public class QuestionData
    {
        public Question[] questions;
    }

```

### Snippet of the JSON, there is more but this is enough to make it clear what it does
```JSON
{
	
	"questions": [
		{
		  "fact": "Hackers kunnen toegang krijgen tot uw persoonlijke gegevens door uw wachtwoord te raden.",
		  "isTrue": true,
		  "explanation": "Deze feit is waar omdat hackers toegang kunnen krijgen tot persoonlijke informatie door wachtwoorden te raden vanwege veelvoorkomende kwetsbaarheden. Zwakke wachtwoorden, hergebruik van wachtwoorden voor verschillende accounts, social engineering-tactieken en aanvallen met brute kracht dragen allemaal bij aan het risico."
		},
		{
		  "fact": "Biometrische authenticatie is altijd veiliger dan het gebruik van een wachtwoord.",
		  "isTrue": false,
		  "explanation": "De bewering is niet helemaal waar, want hoewel biometrische authenticatie bepaalde voordelen heeft, is het niet altijd veiliger dan het gebruik van een wachtwoord. Biometrische gegevens kunnen worden gerepliceerd of vervalst, waardoor ze kwetsbaar zijn voor ongeoorloofde toegang. Bovendien, als biometrische gegevens worden gecompromitteerd, kunnen deze niet worden gewijzigd zoals een wachtwoord, wat een veiligheidsrisico op de lange termijn vormt."
		}
	]
}

```

```cs
[System.Serializable]
public class Question
{
    public string fact;
    public bool isTrue;
    public string explanation;
    
}

```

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

## Answering
For answering the questions we use the data we got when a question was chose to check which answer is the correct one, when a correct or incorrect answer is chosen we activate the corresponding animation which reveals to the player whether they got it correct or not. if the answer is correct we award the player a point and start the transition coroutine. If the player answers incorrectly they get a popup which contains an explanation for why the answer they chose was wrong, when this happens we only move on to the next question once the player has closed the popup which gives the player time to read the explanation. 

![image](https://github.com/T3rabyte/Examen/assets/58071327/ce85ee5d-1586-4d13-baf2-8dca33bbcb5b)


```cs
public void UserSelectTrue()
    {

        animator.SetTrigger("True");
        if (currentQuestion.isTrue)
        {

            
            correctAnswers += 1;
            Debug.Log("CORRECT!");

            StartCoroutine(TransitionToNextQuestion());
            
        }else
        {
            Debug.Log("WRONG!");

            float random = UnityEngine.Random.Range(0, 1);

            //handles the chance of any effect happening, when entering chances make sure to 
            //keep in mind that popup will only activate if the number is equal to or lower than the given float value
            //freeze effect works the same way except for that the value generated has to be equal to or higher than the given float value
            if(random <= chanceP)
            {
                Popup.SetActive(true);
            }
            
        }

        
    }


    //does the same as above but for "false"
    public void UserSelectFalse()
    {
        animator.SetTrigger("False");
        if (!currentQuestion.isTrue)
        {
            correctAnswers += 1;
            Debug.Log("CORRECT!");

            

            StartCoroutine(TransitionToNextQuestion());
            
        }else
        {
            float random = UnityEngine.Random.Range(0, 1);

            //handles the chance of any effect happening, when entering chances make sure to 
            //keep in mind that popup will only activate if the number is equal to or lower than the given float value
            //freeze effect works the same way except for that the value generated has to be equal to or higher than the given float value
            if(random <= chanceP)
            {
                Popup.SetActive(true);
            }
            

            Debug.Log("WRONG!");

            
        }
        
    }
```

```cs
//gives the program some time to register the next question
    IEnumerator TransitionToNextQuestion()
    {

        yield return new WaitForSeconds(timeBetweenQuestions);

        //SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex);
        SetCurrentQuestion();
    }

```


## Win & Lose
```cs

private void Update()
    {
        //handles the conditions that have to be met to activate a win or a lose
        if (correctAnswers >= 15)
        {
            Win();
            networkVarManager.gameFinished = true;
            networkVarManager.ShowScreenServerRpc();
            
        }
        else if (timer.TimeLeft <= 0f && correctAnswers <= 14)
        {
            Lose();
            networkVarManager.ShowScreenServerRpc();
            
        }

```

# polish
For polish we decided to change the text data to use JSON for ease of use and it allows for longer term maintenance by allowing the player to add their own questions.


```cs
 string filePath = Path.Combine(Application.streamingAssetsPath, "JSONText.json");
        if (File.Exists(filePath))
        {
            string data = File.ReadAllText(filePath);
            var questionData = JsonUtility.FromJson<QuestionData>(data);
            questions = questionData.questions;
        }
        else
        {
            Debug.LogError("Questions JSON file not found!");
        }
```

```cs
[System.Serializable]
public class Question
{
    public string fact;
    public bool isTrue;
    public string explanation;
    
}

```


snippet of the JSON, there is more but this is enough to make it clear what it does
```JSON
{
	
	"questions": [
		{
		  "fact": "Hackers kunnen toegang krijgen tot uw persoonlijke gegevens door uw wachtwoord te raden.",
		  "isTrue": true,
		  "explanation": "Deze feit is waar omdat hackers toegang kunnen krijgen tot persoonlijke informatie door wachtwoorden te raden vanwege veelvoorkomende kwetsbaarheden. Zwakke wachtwoorden, hergebruik van wachtwoorden voor verschillende accounts, social engineering-tactieken en aanvallen met brute kracht dragen allemaal bij aan het risico."
		},
		{
		  "fact": "Biometrische authenticatie is altijd veiliger dan het gebruik van een wachtwoord.",
		  "isTrue": false,
		  "explanation": "De bewering is niet helemaal waar, want hoewel biometrische authenticatie bepaalde voordelen heeft, is het niet altijd veiliger dan het gebruik van een wachtwoord. Biometrische gegevens kunnen worden gerepliceerd of vervalst, waardoor ze kwetsbaar zijn voor ongeoorloofde toegang. Bovendien, als biometrische gegevens worden gecompromitteerd, kunnen deze niet worden gewijzigd zoals een wachtwoord, wat een veiligheidsrisico op de lange termijn vormt."
		}
	]
}

```