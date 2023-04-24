
This is the troubleshooting page. Most potential problems are addressed here. However, if you are still in need of some help, then you can contact [cmet.ffq@ugent.be](mailto:cmet.ffq@ugent.be).

# 1. Food item is not present in the reference list
We update the reference list regularly, but it may be incomplete. The absence of a food item is usually revealed by running the FFQ.calculate.fibres() function. 

For example, if avocados are not present in the reference list, the error message would be:

`Error in FFQ.calculate.fruit.fibres(FFQobject = FFQobject, ignore.groups = ignore.groups) : 
The following groups are not included in the reference list: Avocado`

The solution is often addressed in the error message. You can add food items to reference lists with functions:
* `FFQ.add.fruit()`
* `FFQ.add.vegetable()`
* `FFQ.add.nut()`
* `FFQ.add.grain()`

## 1.2. Adding the food item to the reference list
Adding a food item with an `FFQ.add._()` function can be tedious as it requires quite some information. To make it as easy as possible, you can follow these steps. We are going to use avocados as an example in the explanation.

* Find the average weight and amount of fibre gr/100g of avocados on [www.fdc.nal.usda.gov](http://www.fdc.nal.usda.gov/). 
For example, the average weight of an avocado is 170g and the amount of fibre gr/100g is 6.7g.

* Find the dietary fibre composition of avocados in literature, e.g. via _Marlett (1992) Content and composition of dietary fiber in 117 frequently consumed foods_. The composition of avocado is SDF: 0.5% hemicellulose, 0.8% pectin / IDF: 0.9% hemicellulose, 1.4% cellulose, 0.2% pectin, 0.1% lignin.
* Add avocado to the reference list **WITH FIBRE COMPOSITION IN %**:
FFQobject <- FFQ.add.fruit(FFQobject = FFQobject, Fooditem = Avocado, Average_weight = 170, Amount_of_fibre_g.100g = 6.7, SDF_Hemicellulose =0.5, SDF_Pectin=0.8, ISD_Hemicellulose=0.9, ISD_Cellulose=1.4, ISD_Pectin=0.2, ISD_Lignin=0.1, RS1=0, RS2=0, RS3=0, Chitin=0, Fructan=0)










# More troubleshooting
There may always be issues that arise. We will update this page with answers to new problems as they occur. As a result, this page will always be dynamic and under construction.
![](https://external-content.duckduckgo.com/iu/?u=http%3A%2F%2Fwww.mobygames.com%2Fimages%2Fshots%2Fl%2F292311-bob-the-builder-bob-builds-a-park-windows-screenshot-here.png&f=1&nofb=1&ipt=857c44ff17dcca40690a9a897199618bc68cdca395d59125c128114d2601ff05&ipo=images)