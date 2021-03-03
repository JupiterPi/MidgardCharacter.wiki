# API

## DTOs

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
LevelUpDTO[] levelUps  
RewardDTO[] rewards  
PPRewardDTO[] ppRewards  
LearningDTO[] learnings

***

**AttributeDTO**

String name
int value
int bonus

***

**