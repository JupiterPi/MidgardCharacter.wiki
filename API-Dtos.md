## Display DTOs

**CharacterMetaDTO**  

String id  
String userId  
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
String createdAt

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
boolean learned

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
int pp

***

**LevelUpCreateDTO**

String characterId  
int level  
String attribute  
int increase  
int ap

***

**LearningCreateDTO**

String characterId  
String skillName  
*coming soon:* ~~boolean starting~~  
int newBonus  
int percentageGold