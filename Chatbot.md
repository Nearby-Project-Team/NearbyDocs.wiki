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

**Rule Based Chatbot Scenario**
|Elderly|Chatbot|
|:-|-:|
|안녕||
||반가워요|
|서울 날씨 알려줘||
||서울특별시의 온도는 이십일쩜오도이고, 비가 오지 않습니다.|
|농담 해줘||
||침대를 밀고 돌리면? 배드민턴.|
|운세 어때||
||좋은 만남이 있을지도 모릅니다.|
|지금 몇시야||
||지금은 9월 15일 0시 41분 입니다.|
|할 일 알려줘||
||원하시던 요청은 ('2023년 9월 17일 9시 30분', '프로젝트 A 정기 회의', 'ONCE'), ('2023년 9월 17일 12시 정각', '홍길동과 점심 식사', 'ONCE') 입니다.|

***

<br>

For more information, check out the README page in the Rule Based Chatbot Repository

### Deep learning Chatbot

We used pre-trained koGPT2 model and this [opensource](https://github.com/haven-jeon/KoGPT2-chatbot).   
And we fine-tuned our model with our custom dataset.   
We deployed our model by torchserving in the on premise GPU server.   
For more information, check out the README page in the Deep learning Chatbot Repository