## Added features
* Added ability to name shopping lists and give them a description
* Improved the displaying of shopping lists on the main scene
## Bug fixes
* 
## Refactor
### List model refactor
One area of the code that we decided to refactor was how shopping list information was represented in the database and the application. A new shopping list model class was created to replace the old method of storing lists to make their use clearer and easier to use in code. Previously lists were stored as Ids attached to each item so that when we wanted to add a FoodItem to a list we needed to create and new Item and add a reference to the FoodItem and the ListId, which is shown in the image below
![image](https://user-images.githubusercontent.com/79772678/195969003-70fa83b2-9631-48a2-a221-be4aa221fe59.png)
Our refactor adds a new shopping list model class that replaces the old Item class. It removes the need for a listId and stores references to each FoodItem in the list. 
![image](https://user-images.githubusercontent.com/79772678/195970222-e416f539-678f-4846-a801-10376efbb2f1.png)

