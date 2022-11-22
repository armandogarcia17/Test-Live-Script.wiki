# Fuel Economy Analysis
![image_0_png](https://user-images.githubusercontent.com/118844744/203406253-1e2e93b8-9372-4373-b47c-fc1ce9efbdfa.jpg)

This is an example of data analysis on historical fuel economy data. We have data from various cars built from year 2000 up to 2012. In this report, we will automate importing data from spreadsheets, creating customized plots, splitting data into groups, and interactively applying custom curve fits.

We can share our results using an interactive Fuel Economy App or by exporting this Live Script as documentation of our analysis.

![image_0_png.jpg](Fuel_Economy_images/image_0_png.jpg)

  
# Import Data into Table

Import the data from Excel 

```matlab:Code
data = importfile('2006dat.xlsx')
```

# Visualize Data

Plot MPG versus Rated Horsepower

```matlab:Code
createfigure(data.RatedHP,data.MPG)
```

# Visualize Data in Groups

Notice there are clear "bands" of data; we may find it useful to separate these bands into distinct datasets and analyze them independently. We can easily visualized grouped data using a grouped scatter plot. Embedded Task App

```matlab:Code

```

# Extract City Data

We now extract City Data using [logical array indexing](matlab: web(fullfile(docroot, 'matlab/matlab_prog/find-array-elements-that-meet-a-condition.html'))). 

```matlab:Code
city = data(data.City_Highway == "city",:)
```

# Model City Data

We can consider fitting a standard curve (polynomial, power, etc.) to our dataset, but in this case, we already know the general form of the variable relationships. 

$$
\textrm{MPG}=b_1 +\frac{b_2 }{\textrm{RatedHP}}
$$

We can use this equation to fit a custom curve to our data using the [Curve Fitting Tool](matlab: cftool). 

```matlab:Code
model = createFit(city.RatedHP,city.MPG)
```

# Predict MPG from Rated HP

```matlab:Code
model(370)
```
