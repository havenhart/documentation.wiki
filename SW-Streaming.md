# Known Issue When the Application is Updated
Due to using Protected Local Storage, when the application is update the data will become corrupted and you will need to clear your Local Storage data. The exact method of clearing your Local Storage will differ depending on your browser. Just remember to refresh your browser after clearing the Local Storage.

![image](https://user-images.githubusercontent.com/7614876/188364747-9bd63ed9-00e7-41a2-b29d-cf1ca8f39f15.png)
 
# Step 1: Dashboard Setup
<img src="https://user-images.githubusercontent.com/7614876/188349475-7bbdcc96-7d33-4d39-8ee5-ee1446342377.png" width="800"/>

## Managing Heroes and Foes
Before you can actually do anything with the dashboard, you must first add your Heroes and Foes to their respective grids.

You do this by clicking the Add Character button. 

![image](https://user-images.githubusercontent.com/7614876/188349918-88034acc-f5cf-47ee-867d-67fdfc9e8b36.png)

You will be prompted for a Character Name. Note this value must be unique to the grid.

![image](https://user-images.githubusercontent.com/7614876/188350643-c7d316b5-0c52-4e60-b20a-039efd824ba1.png)

If you wish to remove all of the Characters from a grid, you can click the Remove All button.

![image](https://user-images.githubusercontent.com/7614876/188352743-3eab6ce1-d84f-41e3-9b04-216666e00bad.png)

Finally, if your Browser Sources aren't displaying the proper data, you can force them all to refresh by clicking the Ping button.

![image](https://user-images.githubusercontent.com/7614876/188352866-255b0e40-bcf9-45e7-9051-30ff6b53b1ec.png)

Once a Character is added to the grid, you may edit its other properties. You can click on the character's Name to modify its Hindrances and Edges that relate to the Encounter Tracker. Bennies, Wounds, Fatigue, Player Name, Pronouns, and Social values will be utilized by the OBS Browser Sources that can be added later in this tutorial. Note that Player Name, Pronouns, and Social are optional values that are not required for the Encounter Tracker or Browser Sources. They just provide additional information if you wish to display it.

![image](https://user-images.githubusercontent.com/7614876/188350937-2229daa5-e5cb-4dcb-aa00-d23eafc92851.png)

## Editing a Character
Each Character will have two or three Actions available to them depending on if they are Heroes or Foes.

The available Actions for Heroes are Rename, Delete, and Copy Browser Source URL.

![image](https://user-images.githubusercontent.com/7614876/188351441-60208817-9874-4645-bf41-0f84af973caf.png)

While Foes only have Rename and Delete.

![image](https://user-images.githubusercontent.com/7614876/188351538-525076d8-17e2-4ddb-97bb-8b3eb550daa4.png)

# Step 2: Running an Encounter
Once all of your Heroes and Foes have been added to their grids, you are ready to run an Encounter!

## Including Extra Jokers
By default the Action Deck contains two Jokers. You may add two more by checking the "Use 4 Jokers instead of 2" checkbox.

![image](https://user-images.githubusercontent.com/7614876/188353564-1fbc969e-b555-485a-856b-fb6ee8f34de7.png)

## Starting an Encounter
You must have at least one Hero and one Foe in the grids to be able to start and encounter. Click the "START ENCOUNTER" button to populate the Encounter Tracker with your Heroes and Foes and their dealt cards for round 1. Starting an Encounter will force all of the Browser Sources to refresh.

![image](https://user-images.githubusercontent.com/7614876/188353703-fb9b1459-05de-4d21-b3a7-cbbfb1f04618.png)

<img src="https://user-images.githubusercontent.com/7614876/188353807-0a045608-6af8-497b-aa5a-fb0aa1adb79d.png" height="450"/>

Once an Encounter is started, certain properties for each character will no longer be editable. In order to make changes you will have to end the encounter, make your changes in the grids, then start a new Encounter.

## Controlling an Encounter Round
### Setting the Active Combatant
The currently active Combatant his highlighted in blue. You can double-click a Combatant to make it active manually.
You can also move up and down the Encounter Tracker by using the Previous and Next buttons in the lower right of the Tracker.

![image](https://user-images.githubusercontent.com/7614876/188357863-b4e9a8ce-35bb-44e3-9e18-f242098145b7.png)

### Dealing a Card, Selecting a Card, and Going on Hold
In order to deal an additional card to a Combatant, double click the card with a dotted circle and the + symbol. You can then select the card you want to use by double-clicking on it so that it has a bold outline. You can double-click the selected card to go On Hold which will highlight the card in yellow.

### Starting the Next Round
Click the Next Round button to deal cards for the next round and select the first Combatant.

![image](https://user-images.githubusercontent.com/7614876/188358020-7a808cc5-a985-4595-9033-afb0c3b5a9a9.png)

## Ending an Encounter
Once the Encounter is complete you can click the "END ENCOUNTER" button. You will be asked if you want to remove the Foes from the Foe grid. Clicking Yes removes all Foes from the grid before ending the Encounter. Clicking No leaves the Foes in the grid and ends the Encounter. Clicking Cancel cancels the ending of the Encounter.

![image](https://user-images.githubusercontent.com/7614876/188358057-b3e948f0-ffb1-4021-85b0-3a43b6cde7ab.png)

![image](https://user-images.githubusercontent.com/7614876/188358113-efb4a3ed-af04-44bc-a232-694f788090da.png)

# Step 3: Add Browser Sources to OBS Studio
Follow the below steps in OBS Studio for each Hero to add them to your Scene layout.
1. Click to add a new Source and create a Group.
2. Name the Group in a way that clearing labels the group for a Hero.

![image](https://user-images.githubusercontent.com/7614876/188360241-49a97873-3e2e-4733-8c46-e8c2208d0233.png)

3. Click the Copy Browser Source URL button on the SW Streaming Dashboard for the Hero.

![image](https://user-images.githubusercontent.com/7614876/188360306-8fc1f711-75a4-46c9-8d1f-c0d40bbe6cce.png)

4. Click to add a new Source and create a Browser Source.

![image](https://user-images.githubusercontent.com/7614876/188360426-0b434ecb-3870-4c7c-9d7d-6d8937e3270d.png)

5. Paste the value into the URL field then scroll down to the bottom and check "Refresh browser when scene becomes active". Then Click OK.

![image](https://user-images.githubusercontent.com/7614876/188360542-4dcd4dd5-264a-45bc-b43b-c55439c194ad.png)

![image](https://user-images.githubusercontent.com/7614876/188360655-86e8721b-9178-4e28-9f67-da4c7ecf42a8.png)

6. Right-click on the Browser Source and click Filters.

![image](https://user-images.githubusercontent.com/7614876/188360803-3ad0037d-5948-4851-a2a6-bf139cd2479b.png)

7. Add an Effect Filter.
8. Click Chroma Key and then click OK. Then click Close.

![image](https://user-images.githubusercontent.com/7614876/188360931-12c0e573-d6f2-49df-b776-2197e9ec3016.png)

9. Click to add a new Source and create a new Video Capture Device and click OK.

![image](https://user-images.githubusercontent.com/7614876/188361028-51de1ee6-f781-458e-99b8-b1302aa0b401.png)

10. Drag and drop the Browser Source into the Group you created.
11. Drag and drop the Video Capture Device into the Group under the Browser Source.

![image](https://user-images.githubusercontent.com/7614876/188361157-b9a040c0-2af6-4b49-b27b-efe1d5665f11.png)

![image](https://user-images.githubusercontent.com/7614876/188361189-a25577cd-c3fd-45b5-bda6-dc7215ee6616.png)

12. Resize the Video Capture Device to fit within the transparent area of the Browser Source.

![image](https://user-images.githubusercontent.com/7614876/188361268-eb43f440-9b4b-4b13-81e9-48bc021446f3.png)

13. Select the Group and resize it to the size that you like for your Scene.

## Reactivating timed out Browser Sources
If left idle for too long the Browser Sources will time out. To quickly reactivate them, switch to a different Scene and back again. This will reactivate the Browser Sources if you checked the box mentioned in step 5 above.


