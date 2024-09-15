## Pitch
Have you ever created an AI that can play tic-tac-to, reversi, chess, or go and wanted to know how much better your AI is compared to others? Have you ever wanted to prove your superiority to others in the form of beating their AI with your AI? Well then look no further for AI Showdown in the site just for that. AI Showdown will host your AI and force it to fight against another AI the AI that has won against the most AIs is then shown to the the king of AIs the specific game that it was made for. 

## Features
1. **Leader board:** This is to show which AI is the best in each game
   * Shows who made the AI
   * Shows the ranking
   * Shows if school affiliation
2. **User profile page:** This is where users can show off the AIs they have created
3. **Forum:** This is for discussions on how to improve your AI and/or gloat about the AI you have made
4. **Different Game categories:** Games that are played with restrictions on your AI 
   * Time limit 
   * Memory limit 
5. *Contests:* Player hosted contests used for friend groups or schools
   * Can define own rules
   * Can to create a game and uploaded to the site for use in contests (Any uploaded game is subject to being added to the site permanently) 

## Possible Architectures
* A rest API
  * EC2 Instance for maintaining different games and games states as well as respond to different AIs
* Website
  * Uses the EC2 Instance to show a game that is currently running
* Database
  * Probably hosed in EC2 instance for bugged restrictions
  * MySQL Probably or Neo4j if we want to suffer
