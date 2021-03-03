# API

## Routes

GET /characters  
-> CharacterMetaDTO[] (all meta data about the characters from or shared with the logged in user)

GET /character/{characterId}  
-> CharacterDTO

POST /reward (RewardCreateDTO)  
-> CharacterDTO

POST /ppReward (PPRewardCrateDTO)
-> CharacterDTO

POST /learn (LearningCreateDTO)
-> CharacterDTO

POST /levelup (LevelUpCreateDTO)
-> CharacterDTO

_INFO: Missing history and reverting features (coming soon)._