Welcome to the cocktail-recipes wiki!

# Backend Improvements
## Data Model
* Ingredients and Measurements should be in their own models with a foreign key. Since there are a variable amount of ingredients (more or less than 15), always having a set amount per cocktail is really limiting. This also makes it difficult if you ever wanted to generate reports or filters on ingredients/measurements.
* Alcoholic should probably be a boolean and renamed to `is_alcoholic`
* Tags should be a separate model with a foreign key.
* All of the migrations could probably be condensed down, they were done piecemeal and could be reduce down.

## Views
* The data needs to be paginated for performance.

# Frontend Improvements
## UI
* Show ingredients with "Show More" or ellipses so that it is clear that they are also being searched on
* Highlight the words that are matching on a search
* Fix bug where the filters aren't resetting when redirecting back from details page
* Check a11y compliance and fix any errors

# Both
* 100% unit test coverage