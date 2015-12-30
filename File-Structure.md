## /admin
All backend admin functions

### /admin/competitions
Competition admin - adding events/meetings/shoots/scores

### /admin/ranking
Ranking admin - contains two functions:
algorithm.php - Selects all competitors from a specific shoot and recalculates
their live rating based on their performance in that shoot. It DOES NOT commit that rating
to the ranking system or update the rankings in any way.

createranking.php - Publishes a new ranking. It must be run AFTER algorithm.php has been run
to update competitor ratings based on relevant shoots, and should only be run once in order to produce a single weekly/monthly/periodic ranking.

## /explore
Front end. Includes:
* Current ranking page
* Competitor Search & Profile Pages
* Meeting/Event/Shoot Search & Detail Pages

## /query
Front end interactive - 

## /images
### /images/style
Placeholder & style files for frameworks

## /javascript
js framework files

## /style
css files

## /scripts
Not production - bucket of non-live scripts & sql calls for integration to other pages