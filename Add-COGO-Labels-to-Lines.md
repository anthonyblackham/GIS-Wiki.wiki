Generally speaking when it comes to surveying, most exhibits are done in AutoCAD, but lets say you're using GIS and you want to provide an exhibit with all the same information such as the survey calls, bearings, distances etc. You could use a [parcel fabric](http://desktop.arcgis.com/en/arcmap/latest/manage-data/editing-parcels/what-is-a-parcel-fabric-.htm) but if you're just trying to make one exhibit that may be too involved and you might not have the correct dataset. You can use a [dimension feature class](http://desktop.arcgis.com/en/arcmap/10.3/manage-data/dimensions/what-are-dimensions-.htm) but they take a bit of work to get the styling right and even then you are only getting distances, not bearings (at least not without some interesting field calculations). The other solution is to add COGO attributes to your lines - this way you can set up label expressions to not only include distances but bearings as well.

I'm going to assume you know how to create a line feature class and that you've already done it. I'm also going to assume you know how to use COGO tools to create a traverse.

### Add COGO Attributes

You have your line you want to label with survey calls. First we need to add COGO attributes.
- Open ArcCatalog
- Go to the top `Customize` toolbar and choose `Customize Mode`

![customize](https://user-images.githubusercontent.com/10035308/27197307-9320d2a4-51c2-11e7-8e9b-c8b61982b4b3.PNG)

- Click `New` and name it `COGO`
- Select the `Commands` tab and search for `COGO`
- Drag the `Create COGO Fields` to the COGO toolbar you created

![cogocommand](https://user-images.githubusercontent.com/10035308/27197313-938ac506-51c2-11e7-8ba1-bd1098fe9dc6.PNG)

- Navigate to your line feature class and click on it once to highlight it
- Click the `Create COGO Fields` button (Make sure that you are not in an open edit session and that your features aren't active!)
- If it is successful it will pop up with a message saying your fields have been created. 

![cogofieldsadded](https://user-images.githubusercontent.com/10035308/27197315-93b9fcd6-51c2-11e7-90e5-75e9d7715226.PNG)

- You can verify this by checking the fields in your feature class, it will have Direction, Distance, Delta, Radius, Tangent, ArcLength, and Side.

![cogofields](https://user-images.githubusercontent.com/10035308/27197314-93a12dfa-51c2-11e7-9134-5271eb823319.PNG)

### Update COGO Attributes

Once you've added the COGO Fields to your feature class, you can update your fields with the COGO Tools toolbar.

- Select the Lines you want to add COGO attributes to
- Click the `Update COGO Attributes` button 

![updatecogoattributes](https://user-images.githubusercontent.com/10035308/27197311-93707d04-51c2-11e7-93c5-44f0a38faaf8.PNG)
![cogotoolbar](https://user-images.githubusercontent.com/10035308/27197304-92b69768-51c2-11e7-88cc-818f3a8303a9.PNG)

- If you get the following warning it's a polyline or something else but you can use the [Split Line at Vertices](http://pro.arcgis.com/en/pro-app/tool-reference/data-management/split-line-at-vertices.htm) tool) or you can use the `split into COGO line` tool 
![splitintocogo](https://user-images.githubusercontent.com/10035308/27201609-269dcc7a-51d3-11e7-9ab4-332f351dbaf8.PNG)


![couldnotupdate](https://user-images.githubusercontent.com/10035308/27197305-92b69d9e-51c2-11e7-912a-fe87233a2c62.PNG)

This is what my drawing looks like now:

![finalnolabel](https://user-images.githubusercontent.com/10035308/27197308-932708a4-51c2-11e7-9180-715f88aa3200.PNG)

### Label COGO Fields

- Open your `Layer properties`
- Select the `label` tab

![label](https://user-images.githubusercontent.com/10035308/27197312-9385ca7e-51c2-11e7-888c-7b95b2725e9b.PNG)

- Check `Label features in this layer`
- Method `Label all the features the same way`
- Click `Expression`
- Choose the python parser and add `[Direction] + "\n" + [Distance]`

![lableexpression](https://user-images.githubusercontent.com/10035308/27197309-933d55b4-51c2-11e7-9984-df8b5854ea9b.PNG)

- In placement properties for the maplex engine I chose street address placement without stacking labels. You can play with the labeling to find out what will work best for the layout of your own map.

![final](https://user-images.githubusercontent.com/10035308/27197306-93139a4e-51c2-11e7-8e50-3562350318ea.PNG)







 