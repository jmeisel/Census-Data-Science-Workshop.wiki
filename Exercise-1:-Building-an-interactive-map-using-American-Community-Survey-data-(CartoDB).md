### Overview
In this exercise we will use American Community Survey data on occuputation, to map the Population of Female and Male Computer Science workers in the state of Texas.  At the end of this exercise, you will have created an interactive map using CartoDB that you can share:
![CartoDB Final](https://github.com/jmeisel/Census-Data-Science-Workshop/blob/master/Images/CartoDB%20Final.png)

### Step 0 - Preparing the data

In interest of time, the dataset has already been prepared that will allow you to quickly upload into CartoDB.  There are multiple approaches to get this data, including American Fact Finder (guided experience) and CitySDK (programmatic).  The key point of consideration, is that often times you will need to merge layers, or merge data values with geographic shapes in order to get your data in the right format.  This image describes the workflow we did ahead of time for you:

![Preparing the data](https://github.com/jmeisel/Census-Data-Science-Workshop/blob/master/Images/Preparing%20the%20data.png)

### Step 1 - Importing Data into CartoDB

If you're new to CartoDB, **making an account is easy.** Just click [THIS LINK](http://goo.gl/forms/PfhLNxXidL) and follow the instructions. These accounts are a level-up from our standard free accounts because we <3 you!

#### Welcome to your CartoDB Dashboard!

**The Dasboard** is like the command center for managing your datasets, maps, and account.

![Dashboard](http://i62.tinypic.com/bgr9et.png)

The blue bar on top allows you to:
* Navigate between your maps and datasets
  * Datasets are the backbone of your map visualization. It is important to note that by switching to the **datasets view**, you can work with the data stored on the CartoDB database directly.
* Visit our [CartoDB gallery](https://cartodb.com/gallery/)
* Learn new skills on our [documentation page](http://docs.cartodb.com/).


By clicking the icon on the far right you can:
* Manage your **account settings**
* Visit your **public profile**
* View your **API key**
  * Which will be important for using our APIs and some external tools such as OGR.

![image](http://i61.tinypic.com/16mnbt.png)

### Time to make our first map!

Let's begin by clicking the **green New Map button**. 

![button](http://i60.tinypic.com/242ty7k.png)

Then choosing to **Connect Dataset**.  Then download the zip file **texas_county_geographies.zip** from the Data directory in the Code section of this repo.  (you don't want to unzip -- just keep the whole thing as a zip file)

### Step 2 - Customizing your Map

Once imported, your data should appear as follows.  The orange shading indicated that the map is showing all the polygons for the counties in Texas.  In a moment, we will modify to select the specific columns of data we need.

![CartoDB Import](https://cdn.rawgit.com/jmeisel/Census-Data-Science-Workshop/master/Images/CartoDB%20Publish%20Button.png)

There are just a few changes we need to make to customize our map.

a.  Go to Data view and change the column titles to something more legible, such as "Female Computer Science" and "Male Computer Science"
b.  Back in the Map View, on the right hand tool bar, choose a blue choropleth option and select the Female Computer Science column as the primary column of interest.
c.  Finally, also in the right hand tool bar, choose the infowindow settings and for "click" or "hover", select **both** Female Computer Science and Male Computer Science values.  This way, the choropleth map will focus on the Female statistics, with a pop up window where you can dive in and get additional data including the Male statistics.

Your final map should look something like this:

![Final Map](https://cdn.rawgit.com/jmeisel/Census-Data-Science-Workshop/master/Images/CartoDB%20Final.png)

### Step 3 - Publishing your Map

Now we are ready to publish!  Click the **publish** button in the upper right of your screen:
![Publish](https://cdn.rawgit.com/jmeisel/Census-Data-Science-Workshop/master/Images/CartoDB%20Publish%20Button.png)

You should see the following options, and can publish to the web or embed on a website if you so choose.  

![Publish Map](https://cdn.rawgit.com/jmeisel/Census-Data-Science-Workshop/master/Images/CartoDB%20Publish.png)

### Exercise Complete
