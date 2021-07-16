Welcome to the ACE wiki!

# Intro
ACE is a WPF app assisting structural engineers with the design reinforced concrete column. Columns are designed according to the rules of Eurocode EN 1992. What makes ACE different from others traditional column design calcs? ACE offers advanced features such as capacity check based on 3D interaction diagram, design based on different loads, automated algorithms looking for the most efficient column design or algorithms able to optimise a whole set of columns in different groups. That's why ACE simply stands for **Advanced Column Engineering** !

# App's interface

The app's interface has been designed to be as simple and user-friendly as possible. We have tried to gather all required features and parameters in the same display.

## Inputs
The column design is designed according to the inputs specified by the user. Inputs have been grouped into different categories.

![Inputs](https://github.com/MagmaWorks/ACE/blob/develop/Wiki%20resources/Inputs.png)

### Geometry
Different column cross section geometries can be designed in ACE, from the most common rectangular cross section to L-shaped or T-shaped cross-sections. Custom-shape option enables you to define more complex shapes by playing with 10 parameters. Rebar positions are automatically set depending on the selected cross section shape.

### Rebars
By default, steel reinforcement are placed automatically depending on the selected cross section shape. The available parameters controlling the number of rebars depend on the selected shape too:
* rectangular, L-shaped, T-shaped and custom: number of rebars along X axis and number of rebars along Y axis
* circular: total number of rebars
* polygonal: no parameter, one rebar is automatically places at each corner of the polygon

In the case where the rectangular shape is selected, you can define manually the position of the rebars by ticking the box "Advanced rebars" at the very bottom of the inputs panel and by defining their positions in the associated data grid. This useful feature enables you to define complex bar layout and has proved to be particularly useful in the case where you are considering a badly built column with defects in the bar positions and you need to prove the column capacity is still ok.

Bars diameter is controlled by the input "Bars diameter (mm)" in the category "Design" of the inputs panel. The diameter can be either selected from the list or input manually. Manual input is useful when you are considering non standard bars, old bar diameters or diameters from non European countries.

### Material
Two materials need to be defined: concrete for the column and steel for the rebars. Usual concrete and steel grades are available in the lists but you can also define custom grades by selecting "Custom" and defining manually the material elastic modulus and strength.

### Loads
A column load is defined by an axial load (in kN) and a bottom and top moment in X and Y (in kNm). You can define one or multiple loads per column. In the situation where you have defined multiple loads, the calc and checks will be according to the selected load.

### Design parameters
The "Design" category gathers different parameters like the number of rebars mentioned above or the fire design parameters.

## Outputs
The ouput panels gives the user visual description of the column layout and detailed analysis of its performance under the load applied.

![Outputs](https://github.com/MagmaWorks/ACE/blob/develop/Wiki%20resources/Outputs.png)

### Column layout
The first top left panel displays the column and rebar layout. If you are using the Isotherm 500, Zone method or Advanced method for fire design, clicking on the fire at the top right of the panel will display the temperature profiles used for the fire design.

### Calcs
The bottom left panel shows all the calcs performed by the app. The calc details, the reference of the equations used and the outcome of each calculation is displayed. The calc used here is directly coded by using classes defined by the open source SCaFFOLD framework also developed by Magma Works.

### 3D interaction diagram
The top right panel displays the 3D interaction diagram of the column. This diagram makes the assessment of the column capacity and utilisation visual and explicit. The diagram axis are the axial load N (the vertical axis) and the two moments Mx and My (the two horizontal axis). The diagram computation is based on the paper _"Jérémy Bleyer, Patrick de Buhan. Yield surface approximation for lower and upper bound yield design of 3d composite frame structures. Computers and Structures, Elsevier, 2013"_ that can be found [here](https://www.researchgate.net/publication/258049118_Yield_surface_approximation_for_lower_and_upper_bound_yield_design_of_3D_composite_frame_structures).

![3DInteractionDiagram](https://github.com/MagmaWorks/ACE/blob/develop/Wiki%20resources/3D%20interaction%20diagram.png)

The interaction diagram is very simple to understand. If the selected load - represented by a blue bullet in the graphics - is within the surface of the interaction diagram it means that the column can sustain the applied load. On the contrary if the load lies outside the surface, then the column will collapse under the load applied.

### 3D project view
If you have uploaded multiple columns from ETABS - see "Etabs to ACE" section - then column 3D positions are imported too and you can visualise the columns in the 3D graphics display in the bottom right panel. The selected column will be highlighted.

### Checks and data
The panel on the right gives quick summary of the checks performed. Some data relevant for the column design are also displayed: the design forces (moment design in particular are often different from moment specified in inputes), utilisation ratios and carbon figures. 

Four utilisation ratios are given. The first 3 are according to a force - N, Mx or My - and are the ratio between the current force value and the max allowable value when the two other forces are fixed. for example, considering a set (N,Mx,My), the axial load utilisation is N/Nmax where (Nmax, Mx,My) is on the surface of the interaction diagram. The fourth value is a "radial utilisation ratio" : considering the semi-infinite line starting at the point (0,0,0) and passing through the load position (N,Mx,My), this line intersects the surface at a point (Nmax, Mxmax, Mymax). The utilisation is the ratio between L and Lmax where L = dist((0,0,0),(N,Mx,My)) and Lmax = dist((0,0,0),(Nmax,Mxmax,Mymax)). This utilisation ratio gives less information about the non-used capacity of the column but has the advantage of being quicker to interpret than 3 different values.

Note that when no utilisation ratio can be calculated - e.g. when the semi-infinite line described above never intersects with the interaction diagram - then the value -1% is displayed.

## Etabs to ACE
Magma works developed a plugin to connect ETABS with ACE. This plugin - available in Magma Works Github - enables you to import directly your columns in the ACE interface. The plugin imports the column geometry, loads and position. The biggest strength of this plugin is to enable you to import as many load combinations as you need and avoids you the problem of finding which load combination is the worst for the column: import them all and optimise your column according to all its associated load combinations - see the section "Optimisation" for more details.

## Reports
The column design output can be exported in different format:
* If you are considering a single column, you can export all the calc details in a word document.
* If you want to export the calc details of several columns, you can export them either in separate word docs or in a combine word document.
* If you have designed a big number of columns and just want a summary of the main design parameters of each column, you can create an excel doc gathering all columns info in a spreadsheet.

## Open / Save
The "Open" and "Save" feature work as you can expect them to work. Only thing to note: you can save either the current column design under a .col file, or your whole project including all your columns and potentially your optimisation outputs under a .ace file. Both extension are just renaming of .json file format.

# Column design
Let's dive into the details of the column design now!

## Eurocode checks
Most of the checks performed in the app - actually all the checks except the capacity check! - are using equations directly extracted from the Eurocode EN1992. The non-exhaustive list of checks and calculations performed includes:
* nominal cover for fire and bond requirements
* minimum and maximum steel
* bar spacing
* design moments including second order effects if required
* link spacing

You can find all the details of those calculations in the calc panel.

## Capacity check
The capacity check is performed by calculated the 3D interaction diagram of the column cross section - see section "3D interaction diagram" above. If you are more comfortable with 2D interaction diagrams, the 3 interaction diagrams N-Mx, N-My and Mx-My can be displayed too. There are actually the 3 plans parallel to the plans Oxy, Oxz and Oyz and passing through the selected load point.

![2DInteractionDiagram](https://github.com/MagmaWorks/ACE/blob/develop/Wiki%20resources/2D%20interaction%20diagram.PNG)

# Fire design
Fire design is based on EN 1992-1-2. The fire design of columns is usually based on the tables provided in the code. However, other methods - called simplified methods - are suggested for a more accurate estimation of columns capacity under fire condition. ACE integrates the classic table, the two simplified methods and an advanced method developed based on the calculation of the interaction diagram of the column under fire conditions.

## Temperature curve and temperature profiles
The temperature curve defines the variation of temperature according to time. The temperature curve is needed for the simplified and advanced methods where the calculation of the temperature profiles in the column section is necessary. The calculation of the temperature profiles are done by solving the [heat equation](https://en.wikipedia.org/wiki/Heat_equation). When tables are used, the temperature curve doesn't need to be specified.

Here below is an example of temperature profiles calculated for an L-shaped cross section.

![TemperatureProfiles](https://github.com/MagmaWorks/ACE/blob/develop/Wiki%20resources/TemperatureProfiles.PNG)

The eurocode provides 3 different temperature curves (Section 3.2 EN 1991-1-2). The most commonly used and recommended curve is the standard temperature curve which is used internationally. The external curve must be used for external fires but shouldn't be used unless explicitly mentioned. The hydrocarbon curve can be used for columns located in car parks where typical fires show faster increase in temperature.

## Load combinations
The common method for defining the fire load case is to multiply the considered design load case by a factor 0.7 giving then the fire design load case. However, the Eurocodes allows to define dedicated fire load case. In section 2.4.2 in EN 1992-1-2 is defined the reduction factor for the fire situation. This factor is the ratio between design load values and fire design load values. It is defined as the ratio between the load case DL+SDL+0.5LL and the ULS load combination. Assuming that the ULS combination is the load combination used for the design of the column, the fire load combination is therefore DL + SDL + 0.5LL. This load combination is usually less conservative than 0.7*ULS.

## Methods
The 4 following methods are proposed in the Column Design app: 
* The Table method (Table 5.2a in EN 1992-1-2)
* The 500C isotherm method (ANNEX B.1 in EN 1992-1-2)
* The zone method (ANNEX B.2 in EN 1992-1-2)
* The Advanced method (Magma Works method based on the computation of the interaction diagram of the damaged column. Advanced methods must satisfy Section 4.3 in EN 1992-1-2.)

### Table method
The table method is based on the table 5.2a in the  Eurocode EN1992-1-2. This table provides the minimum thickness and the concrete cover needed for a given fire resistance and for a given ratio between fire axial load and axial load resistance (called &#956;). This method, although very easy and straightforward, has two main drawbacks. First, it is a discrete method, meaning that it provides results for only 3 different possible values of &#956;. The method can therefore only yield conservative results (since associated with a bigger &#956; value than the actual one). Then, this method is only based on the axial load and does not consider moments. The combination of those two observations makes the method sometimes too conservative, sometimes too unconservative. Following methods mitigate those problems by providing systematic solutions considering axial loads and moments.

### Isotherm 500 and Zone Methods
The 500C isotherm and zone methods are methods suggested by the Eurocode. In both methods a certain thickness is calculated and the column section is reduced by this thickness on its exposed edges. The resulting section is assumed to keep the same properties and is then used to calculate the resistance of the column under fire conditions.

It is important to note that the 500C isotherm methods is more suitable for beam designs than column designs. This implies that the design of the column based on the 500C isotherm method might overestimate the actual resistance of the column.

### Advanced method
As the isotherm 500 and the zone method, the advanced method uses the temperature profiles of the column under fire. The temperatures contours enable the calculation of the damaged properties for each "temperature layer". The 3D interaction diagram of the damaged section is then calculated. This interaction diagram is displayed in green in the 3D view. To satisfy fire design the fire load must stand within the fire interaction diagram (ID stands for Interaction Diagram on the picture below).

![FireInteractionDiagram](https://github.com/MagmaWorks/ACE/blob/develop/Wiki%20resources/FireInteractionDiagram.png)

## Comparison of the methods
Graphs presented here below show the minimum LY dimension for a given LX dimension for fire resistance requirements of 120 minutes. First figure exposes curves for the 4 methods for increasing axial dead load and no moment is applied. In second figure, axial load is constant but moment Mx is taking increasing values.

![FireComparison1](https://github.com/MagmaWorks/ACE/blob/develop/Wiki%20resources/FireInfo1.png)

![FireComparison2](https://github.com/MagmaWorks/ACE/blob/develop/Wiki%20resources/FireInfo2.png)

# Design optimisation
ACE enables automated optimisation of your column designs. You can manually improve your design by testing different configurations but you still have a chance to miss a better design because of the huge number of possible parameter combinations.

Two different optimisation processes are provided in ACE:
a single design opimisation that enables you to optimise one column design based on the range of values parameters can take.
a "batch optimisation" that optimises all the columns of your project by creating design clusters and limiting the total number of different designs. It thus combines optimisation objectives and constructibility constraints.

Optimisation algorithms are only available for rectangular and circular columns.

## Single design optimisation

### Step by step process
Single design optimisation helps you to find the best column design able to sustain the load applied on it. The optimisation process could be summarized in the following steps:
1. Select which parameters you want to include in the optimisation process and which parameters you want to keep unchanged. If you don't add a parameter to the optimisation process it will keep the value of your current design.
2. Define the domain of values in which the optimised parameters are allowed to evolve in. The definition of the domain consists in the definition of a minimum value and a maximum value. If you include the dimensions LX and LY in your optimisation, you also need to define an increment in addition to a mininum and maximum value. This means the possible values the parameters can take will be the minimum value plus an integer times the increment.
3. Set the optimisation parameters - see "The simulated annealing" section
4. Choose the objectives driving the optimisation : each desing is assigned a score which depends on the chosen driver. If you set carbon only as the driver, designs will be compared based on their carbon performance and if you choose cost they will be compared based on their cost estimate. If both drivers are selected you can assign a weigh to each driver to give more or less importance to each driver in the designs' score.
5. Select the fire method you want to use for the optimisation. As shown in the "Fire design" section, the table method is very quick to compute but often too conservative. If you want to reach leaner designs you can add one or more of the advanced methods. They will slow down the computing but will improve the designs.
3. You then just need to run the optimisation !

### The simulated annealing
The algorithm used to optimise the column design is called "simulated annealing". This name comes from the "annealing" technique used in metallurgy where a metal is melted, cooled and then melted again. Hopefully this will make more sense after those couple of lines of explanation...

Simulated annealing is a probabilistic - and not deterministic - technique to find the global optimum of a fonction. What probabilistic means is that you can not be 100% sure that the result the algorithm will output will be the real global optimum. Though by increasing the number of iterations or setting correctly the algorithm parameters you can increase your chances to reach the real global optimum.

Starting from an initial configuration, the algorithm moves randomly to a slightly different configuration - all parameters are changed using a Gauss distribution. If the new configuration is better it replaces the current solution. This way, the algorithm moves from better to better solutions. However, it also has the possibility to move to a configuration that is not better based on a probability that depends on a variable T called temperature. This variable T decreases as the algorithm progresses, and the probability to jump to a solution that is not better tends to 0. 

Why does it need to jump to a configuration that is worse than the current one ? This is simply to avoid converging to a local optimum and miss the global optimum. Indeed, if the algorithm is "stuck" around a local optimum, it needs to be able to "jump out" of this optimum to be able reach the global optimum. This temperature variable explains the parallel with the annealing process: assuming the optimum is a minimum, the algorithm moves "down" - like a metal cooling down - but still has the possibility to go up - like a metal melted again - before going down again and hopefully converging to the global minimum.

For more detailed - and surely clearer - explanations, click [here](https://en.wikipedia.org/wiki/Simulated_annealing).

### The optimisation interface
After clicking on the "Single optimisation" button - the big blue brain! - the following window pops up. As explained previously, you just need to select the parameters you want to include in the optimisation, enter min and max value, set the parameters of the algorithm, select the driver(s), the fire methods and click "Design"!

![https://github.com/MagmaWorks/ACE/blob/develop/Wiki%20resources/SingleOptiParameters.PNG](SingleOptimisationParameters)

### An example
Let's consider the column displayed in the picture below.
![SingleOpti1](https://github.com/MagmaWorks/ACE/blob/develop/Wiki%20resources/SingleOpti1.png)
The current design does not satisfy the capacity and fire design checks. As a consequence the utilisation values are not within the 0% - 100% range. We are going to proceed to an optimisation of the design.

After setting all the parameters as explained above, we hit the design button. The following window will then show:

![SingleOpti2](https://github.com/MagmaWorks/ACE/blob/develop/Wiki%20resources/SingleOpti2.png)

This window will give you all the info you need to understand the evolution of the algorithm. In the left panel, you can find the initial design - before the optimisation - and the current best design after N iterations. The score of the current design and the best design found are displayed. Those scores are normalized to the score of the initial design - meaning that the initial design score is 1. You could then think that a better design will necessarily have a score lower than 1. That would actually be true only if the initial design was already satisfying all the checks. In our case, we need a bigger and probably more reinforced column to check capacity and fire design.

Note that the score of a column design is multiplied by 10 per check that is not satisfied. It explains why you can easily have scores higher than 1000.

Once the optimisation is done, you have 2 choices:
1. You are happy with the optimised design suggested, you hit "Accept" and your column design will be updated accordingly !
2. You are not satisfied by the optimised design, you hit "Keep existing", the window shuts and you are design is kepts unchanged

You can repeat the optimisation process as many times as needed. As mentioned before, the algorithm used is probabilistic so it is not unlikely that running the optimisation a second time with the same parameters can provide a better design than the first run!

## Batch optimisation

### How columns are designed in a structure
Unless a structure have a very limited number of columns, it is very unlikely that a structural engineer will design every single column individually. The usual procedure is to group them based on their position, their geometry and the load they are supporting, find the most constraining load in each group and finally design according to this load and apply the design to all the other columns of the group. 

The grouping of columns is usually quite subjective. The size of columns are likely based on the architect's constraints and quite naturally the structural engineer tends to apply the same design to the columns sharing the same geometry. As a result the structure end up with columns sharing the same design but being very differently loaded. 
Finding the most constraining load in a group of columns can be a tricky task. The load applied on a column is commonly defined by 3 forces: one axial load and two moments. How do you then define the "worst load"? Is it the one with the highest axial load ? The one with the highest moment ? The correct answer is probably a mix of both since the capacity of the column described by the 3D interaction diagram is characterized by non-linear interactions between the 3 forces.

When trying to optimise column designs of a structure, the question of how many different designs are acceptable is key. The more designs we accept, the better the global design is but the more complex the construction stage becomes. A balance between optimisation and constructibility constraints needs to be found.

### Clustering columns based on their load
ACE provides a "batch optimisation" tool that solves the issues mentioned above. The idea used here is simple: columns should not be grouped based on their position or geometry but on the load they are taking. Since the load is driving the design of column it seems quite natural to use this criteria to classify columns.

Through the use of widely used clustering techniques, columns are gathered into a set of groups. Each group is represented by a new column whose loads are the union of all the loads of the columns in the group. Each cluster's column is optimised using the same algorithm presented before - see "Single design optimisation" section - and its design is then applied to all the columns forming the group. By controlling the number of clusters you want to form, you set the balance between optimisation and constructibility.

Two optimsiation solutions are offered:
1. A **local optimisation**: this solution keeps the column geometries unchanged and only plays with the rebar design and concrete grade. Columns are firstly grouped by column size and clusters are then formed within each column size group. You therefore end up with a total number of clusters that is (number of column size group)x(number of clusters). Since column geometries are often dictated by the architect's constraints, this solution enables to optimise your design without having to make the architect angry.
2. **A global optimisation**: this solution doesn't assume any initial grouping and forms the clusters from the total set of columns. Your total number of clusters is therefore equal to the number of clusters you have inputed. This option will reach more optimised design that the first one - for an equal total number of clusters - since the column geometries are parameters of the optimisation process. It can however result with columns sharing the same design scattered in the structure. It can be an interesting solution if carried out early in the design process with column sizes based on the load distribution in the structure.

### An example !
There is nothing better than an example, so here is one! In the following example, the building has 1242 columns with 13 different cross sections. We are going to proceed to a local optimisation: cross sections will remain unchanged but rebar design and concrete grade are parameters of the optimsiation.

![BatchOpti1](https://github.com/MagmaWorks/ACE/blob/develop/Wiki%20resources/BatchOpti1.png)

After clicking on the "Batch optimisation" button - the big blue brain with a star - the following window should open:

![BatchOpti2](https://github.com/MagmaWorks/ACE/blob/develop/Wiki%20resources/BatchOpti2.png)

The left panel contains all the parameters for the optimisation. The "Optimisation parameters" section contains the parameters defining the **simulated annealing** algorithm already mentioned in the "Single design optimisation" section. We have here selected "Local clustering (keep existing column sizes)". The number of clusters is left to 2.

The first 3D view displays the load clusters in a 3D space defined by the axis N-Mx-My. The axis are actually normalised to the max values observed so it more precisely N/Nmax, Mx/Mxmax and My/Mymax. The clusters are created by using the K-Means method which is a method widely used in machine learning for example. Other methods are available but the K-Means method has proven to the most satisfying one in terms of the clusters obtained. Each column size group is defined by a colour on the display and each cluster of each group is defined by a variation of its colour. Given that we have 13 size groups and we set the parameter "Number of clusters" to 2, it results in 26 different groups.

The top right panel displays the columns grouped by column size - 13 groups. The bottom right panel displays all the clusters created - 26 groups.

Once the parameters are defined, we hit the start button!

During the optimisation process the window will look like the picture shown below. The cluster columns will be optimised one by one, the one being currently optimised being highlighted on the bottom right panel. Finding the best design for a set of loads consists in fitting the smallest interaction diagram around those loads. During the optimisation the interaction diagram is therefore changing and shrinking as the algorithm finds more optimsed designs.

![BatchOpti3](https://github.com/MagmaWorks/ACE/blob/develop/Wiki%20resources/BatchOpti3.png)

After the optimisation is done, you can apply the optimised designs to the associated columns and/or add the cluster columns as new columns in your column lists. This will enable you to deal directly with 26 columns if you want to tweak the optimised designs instead of dealing with 1242 different columns.

### Report
You might want to export a summary of all the column designs. To do so you can hit the "Excel" button. This will create a workbook composed of 3 spreadsheets:
1. the design parameters of each single column - 1242 lines in the example above
2. the design parameters of the cluster columns and the list of the columns they contains - 26 lines in the above example
3. the 3D position of every column

# Ideas for improvement

Here are a couple of ideas to make the app even better:
* Adapt all features to non-rectangular shapes - some outstanding features to adapt like ETABS import, word report, optimisation, etc.
* Add Pause/Resume/Stop buttons to the optimiser !
* When no design is found by the optimiser, the design is not updated. However it could be that the design could not be found because one or a couple of columns being a lot more loaded than the other columns. A good improvement would be to be able to determine how columns would need to be removed from the cluster to be able to fit a design with the slightly reduced cluster. The removed columns, once identified, could be either assigned a bigger cross-section or let for manual design.
* Investigate and compare different clustering techniques: KMeans groups loads based on the L2-distance in the normalised 3D space N-Mx-My but moments appear to be a lot more constraining than the axial load. Maybe other techniques could lead to more adapted clusters. Idea: clustering based on "radial" distance or weighting of the axis to break the equal weight of the 3 coordinates in the calculation of the L2-distance.
* Accidental design
* Export 3D rebar detailing - e.g. in Revit compatible format
* Find a logo !


