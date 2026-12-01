# steam-games

This app helps customers decide what games to buy by determining which games have the highest values based on their price.

> A course project for **MIST 4600: Computer Programming in Business** at the University of Georgia's Terry College of Business (Fall 2026).

## Problem
Who your user is, what decision they have to make, and why it's hard without your app. (2-3 sentences)
My users are Steam gamers who are looking for a new game to play. They also are trying to get the most amount of enjoyment with the smallest amount of money. My app helps to aggregate all of the appropriate data and suggest choices based on my numerous calculations.

## What it does
My app answers three questions:
1. **Play-Time** Which games give the most hours of play per dollar?
2. **Cost** Do higher costing games get better reviews?
3. **Active-Players** Which games have the largest active player communities relative to their price?
4. **Personalized-Reccomendation** What games would each specific gamer enjoy most?

## Data
The [Steam Games Dataset](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset) on Kaggle, collected in March 2025. The dataset is shared under the MIT License by its creator, artermiloff. This repo uses `steam_games.csv`, a smaller file made for the course: the 1,000 games with the most reviews.

## Built with
- Python and pandas, in Google Colab
- Coming soon: my outside tool

## How to run it
1. Download or open the SteamSteals notebook from the GitHub repository.
2. Download the steam_games.csv file from the repository and upload it to your Google Drive.
3. Obtain a Steam Web API key from https://steamcommunity.com/dev/apikey.
4. In Google Colab, create a new secret named STEAM_API_KEY. Paste your API key as the value and enable notebook access.
5. Run the notebook
6. When prompted, enter a 17-digit SteamID64 for an account with publicly accessible game information.
7. SteamSteals will retrieve the account's owned games and playtime, identify the user's favorite genres, and calculate personalized game recommendations.
8. The program analyzes the Steam dataset and the Steam Web API to retrieve user information. It calculates an overall value score based on player reviews, average hours played per dollar, and estimated owners per dollar.

Note: Private Steam accounts may not provide enough information for personalized recommendations.

## Example output
STEAMSTEALS RESULTS
------------------------
Games owned: 21
Total hours played: 4993.05
Favorite genre: Strategy

TOP 5 PERSONALIZED RECOMMENDATIONS
                  name                             genres  price  \
63   Vampire Survivors         Action, Casual, Indie, RPG   4.99   
8          Garry's Mod          Casual, Indie, Simulation   5.99   
107     Slay the Spire                    Indie, Strategy   8.49   
54   People Playground  Action, Casual, Indie, Simulation   9.99   
13      Stardew Valley             Indie, RPG, Simulation  14.99   

     overall_score  
63           96.76  
8            94.56  
107          93.76  
54           93.71  
13           93.56 

## AI Use Disclosure
I used ChatGPT to assist me with organizing and implementing my SteamSteals project. I primarily used ChatGPT to help create algebraic functions, troubleshoot errors, and better understand how different parts of my code work.

## Author
Patrick Richter
