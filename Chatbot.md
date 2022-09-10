## Chatbot Document Page

***

### [Rule-Based Repository](https://github.com/Nearby-Project-Team/RuleBasedChatbot)
### [Deep learning Repository](https://github.com/Nearby-Project-Team/NearbyProject-Chatbot)

### Chatbot Overview

In Nearby Project, we made both the rule-based and deep learning chatbot.   
Because of the lack of Dataset and computing resource, the performance of our Chatbot is not good.  
So, we decided to use both of the rule-based and deep learning manner.
In the further work, we are going to fine-tune the deep learning model so that we can use only deep learning chatbot.  

***

### Rule-based Chatbot

We implemented the rule-based chatbot with Python and MySQL Database.

**Chatbot Rule list**

|Rule|Description|Keyword|Usage|
|-|-|-|-|
|Schedule|Return a schedule list of the elderly user. | ```일```, ```할일```, ```해야할 일```, ```일정``` | ```일정 알려줘``` |
|Current Time|Return current time. | ```지금 몇시야```, ```몇시인지 알려줘``` | ```지금 몇시야?``` |
|Joke|Return a funny phrase randomly. | ```농담``` | ```농담 해줘``` |
|Fortune|Return a good phrase randomly.| ```운세``` | ```운세 알려줘``` |
|Weather|Find weather and temperature in the location.| (```온도``` or ```날씨```) + ```지역``` | ```서울 날씨 알려줘```, ```대전시 온도 알려줘``` |
***

### Deep learning Chatbot

We used pre-trained koGPT2 model and this [opensource](https://github.com/haven-jeon/KoGPT2-chatbot). 
And we fine-tuned our model with our custom dataset. 