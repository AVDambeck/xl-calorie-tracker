# xl-calorie-tracker
Calorie tracker I wrote in a spreadsheet. I used Libre Office because Foss, but you should be able to import it into your preffered spreadsheet.

I'm no longer using or maintaing this. I'm making it public because I've gotten questions about it.

# Methodology
The overall use for this is design. I was aiming to figure out a optimal diet, and then try to eat close to that. 

1. Make a database of available ingredients.
2. Compare options and pick ingredients based of their price per macro, and taste preference. 
3. Design recipies that hit goals.
4. Eat those recipies for the majority of my diet. At the time I was aiming for 15 meals per week.

# Flaws
There are some pretty big flaws in my approach while designing this tool

1. **Snacks:** Trying to hit all your calories in three meals exactly isn't practical or reccomended. Plan to eat 4-7 times per day: three meals + 1 to 3 snacks. This keeps meal sizes manageable, prevents long gaps in digestion, and allows you more flexibility to listen to your natural hunger cues.
2. **Xl:** If I were to do this again, I would not do it in a spreadsheet. I was scared of coding because I was in art school. Data formats like Yaml or Json are more appropiot, and there are graphing libraries for every programing languge. In particular, Xl is not particularly scalable.
3. **Framing Bias:** More than once this method lead me to miss major aspects of what I was eating. I started this because I was vegan and struggling to eat enough. As an amature body builder, I quickly realized that protein was as significant, if not more, than total calories. However I was nglecting fat intake, fiber intake, the food being edible, etc. The correction for this is to take a more hallistic approach. 
4. **Detail:** Unless you are a professional athlete, tracking every single gram isnt nescessary. By focusing on the 20% of ingredients that make up 80% of your diet (i.e. pork, chicken, broccoli, brussle sprouts, rice, oats, blueberries, bananas, cheese, eggs, clif bars) you can narrow the scope significantly.

# Sucesses
1. Having go-to meals is a winning stratagy.
2. Working by unit price scales the best
3. Database provides dynamism for changing product availablity. 
