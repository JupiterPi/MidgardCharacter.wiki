## Display DTOs

**CharacterMetaDTO**  

String characterId  
String name  
String className  
int level  
String createdAt

***

**CharacterDTO**

String id  
String userId  
String name  
String className  
int level  
int ap  
int ep  
int es  
int gold

AttributeDTO[] attributes  
SkillDTO[] skills  

*added later with history page:*  
~~LevelUpDTO[] levelUps~~  
~~RewardDTO[] rewards~~  
~~PPRewardDTO[] ppRewards~~  
~~LearningDTO[] learnings~~

***

**AttributeDTO**

String name  
int value  
int bonus

***

**SkillDTO**

String name
int bonus
int attributeBonus
int totalBonus
int teCost
int epCost
int pp

***

*added later with history page:*
**LevelUpDTO**, **RewardDTO**, **PPRewardDTO**, **LearningDTO**

## Post DTOs

**RewardCreateDTO**

String characterId
int ep    
int gold

***

**PPRewardCreateDTO**

String characterId  
String skillName  
int ppAmount

***

**LevelUpCreateDTO**

String characterId

**LevelUpCreateFeedbackDTO**

CharacterDTO newCharacter  
int newLevel  
String increasingAttribute  
int attributeIncreasedBy  
int attributeIncreasedTo  
int apIncreasedBy  
int apIncreasedTo

***

**LearningCreateDTO**

String characterId  
String skillName  
float percentageGold