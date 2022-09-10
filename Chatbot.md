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

|Rule|Description|
|------|------|
|Schedule| Keyword : "일", "할일", "해야할 일", "일정" <br/> Documentation unfinished. |
|Current Time| Keyword : "지금 몇시야", "몇시인지 알려줘" <br/> Documentation unfinished. |
|Joke | Keyword : "농담" <br/> Return a funny phrase randomly. |
|Fortune|Keyword : "운세" <br/> Return a good phrase randomly.|
|Weather|Keyword : "날씨" + "지역" <br/> Find weather and temperature in the location.|

***

### Deep learning Chatbot

We used pre-trained koGPT2 model and this [opensource](https://github.com/haven-jeon/KoGPT2-chatbot). 
And we fine-tuned our model with our custom dataset. 