# Release 2.0
- Release date: 18 October 2022
- Contributors:
  - Jiazhi Zhou
  - Karan Thakur
  - Michael McCormack
  - Ou-An Chuang
  - Patrick Oliver
  - Samantha Mebius

# Features
## New Functionality
* Added ability to name shopping lists and give them a description ([#112](https://github.com/SE310-Team1/ShoppIt/issues/112))
* Added button to toggle between application themes ([#108](https://github.com/SE310-Team1/ShoppIt/issues/108))
* Display shopping list title and description (on hover) to Main scene ([#110](https://github.com/SE310-Team1/ShoppIt/issues/110))

## Appearance
* Alphabetical ordering when adding and searching for items ([#115](https://github.com/SE310-Team1/ShoppIt/issues/115))
* Added cropped images to food list items ([#127](https://github.com/SE310-Team1/ShoppIt/issues/127) [#120](https://github.com/SE310-Team1/ShoppIt/issues/120))
* Improved appearance of food list card view ([#111](https://github.com/SE310-Team1/ShoppIt/issues/111))
* Improved the displaying of shopping lists on the main scene ([#110](https://github.com/SE310-Team1/ShoppIt/issues/110))

# Bug fixes
* [Fixed inability to access list from Main scene](https://github.com/SE310-Team1/ShoppIt/issues/123)
* [Fixed title and description being reset upon navigating away from NewList scene](https://github.com/SE310-Team1/ShoppIt/issues/129)
* [Fixed title and description not being shown in IndividualList scene](https://github.com/SE310-Team1/ShoppIt/issues/128)

# Refactor
## List model refactor
One area that we decided to refactor was how shopping list information was represented in the application. A new shopping list model class was created to replace the old method of storing lists, which made the shopping lists easier to understand and use. Previously lists were stored as Ids attached to each item so that when we wanted to add a FoodItem to a list we needed to create a new Item object and add a reference to the FoodItem and the ListId into this new Item, which is shown in the image below.

![image](https://user-images.githubusercontent.com/79772678/195969003-70fa83b2-9631-48a2-a221-be4aa221fe59.png)

Our refactor adds a new shopping list model class that replaces the old Item class. The ShoppingList model stores a set of all of the items that are on the list and each new list has a unique Id. It removes the need for a listId as it stores references to each FoodItem in a centralized set. These ShoppingLists are stored in their own table in the database. The previous list from the above image is displayed using the new implementation in the image below.

![image](https://user-images.githubusercontent.com/79772678/195970222-e416f539-678f-4846-a801-10376efbb2f1.png)

This refactor makes working with shopping lists in the code and retrieving lists from the database much easier to understand. Instead of having to retrieve all of the items from the database and check the list Id of each item to get the different lists, we can now just get all of the shopping lists using jpql. The change makes it much simpler to add or remove lists, and it's easier to get all the items in a particular list. It makes it much easier to store new information on lists like a title or a description. This refactor has made how lists are represented in the code more understandable, making the code easier to understand and thus maintain. 

## JPQL query methods in DatabaseManager

## Move FXML styling to centralised CSS file