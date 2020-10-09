Welcome to the Cosnalysis wiki!

Cosnalysis is a statistical analysis application dedicated to providing <visual> results for your skincare routine composition.

### Functionalities 
> Currently, the two functionalities that we would like to accomplish are: 
1. Show an ingredients tier list organized by highest occurring ingredients. 
2. Display the safety levels of the ingredients in the routine. 


### Ingredients tier list organized by highest occurring ingredients
- The idea for this functionality is to do a basic analysis of ingredients of all listed products and order each ingredient by `ingredientFrequency / numOfProducts` or something similar

- We'd like to show this data through using D3.
- Future additions could include ingredient concentration ranking. 
> note: We can get an "estimate" of how much concentration of an ingredient exists in the skincare routine by looking at the ingredient's position in the ingredients list for every product. The higher the ingredient is in the ingredients list, the more the ingredient is used within that product. 

### "Safety" levels the ingredients in the routine.
- Need a way to create a safety level system. 
- We could prepopulate our database with ingredients + a column that is a boolean for whether it is a known comedogenic (pore-clogging) ingredient or not. 
> For now, this functionality needs to be more thought about. 


