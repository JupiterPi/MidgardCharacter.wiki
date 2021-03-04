**Page: My Stuff & My Characters**

GET /characters  
-> CharacterMetaDTO[] (all meta data about the characters from or shared with the logged in user)

***

**Page: Overview & Learn & History**

GET /character/{characterId}  
-> CharacterDTO

***

**Page: Overview**

POST /reward (RewardCreateDTO)  
-> CharacterDTO

POST /ppReward (PPRewardCrateDTO)  
-> CharacterDTO

POST /levelUp (LevelUpCreateDTO)  
-> CharacterDTO

***

**Page: Learn**

POST /learning (LearningCreateDTO)  
-> CharacterDTO

***

**Page: History**

_INFO: Missing history and reverting features (coming soon)._