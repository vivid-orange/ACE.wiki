Welcome to the ACE wiki!

# Intro
ACE is a WPF app assisting structural engineers with the design reinforced concrete column. Columns are designed according to the rules of Eurocode EN 1992. What makes ACE different from others traditional column design calcs? ACE offers advanced features such as capacity check based on 3D interaction diagram, design based on different loads, automated algorithms looking for the most efficient column design or algorithms able to optimise a whole set of columns in different groups. That's why ACE simply stands for **Advanced Column Engineering** !

# App's interface

The app's interface has been designed to be as simple and user-friendly as possible. We have tried to gather all required features and parameters in the same display.

## Inputs
The column design is designed according to the inputs specified by the user. Inputs have been grouped into different categories.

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

### Column layout
The first top left panel displays the column and rebar layout. If you are using the Isotherm 500, Zone method or Advanced method for fire design, clicking on the fire at the top right of the panel will display the temperature profiles used for the fire design.

### Calcs
The bottom left panel shows all the calcs performed by the app. The calc details, the reference of the equations used and the outcome of each calculation is displayed. The calc used here is directly coded by using classes defined by the open source SCaFFOLD framework also developed by Magma Works.

### 3D interaction diagram
The top right panel displays the 3D interaction diagram of the column. This diagram makes the assessment of the column capacity and utilisation visual and explicit. The diagram axis are the axial load N (the vertical axis) and the two moments Mx and My (the two horizontal axis). The diagram computation is based on the paper _"Jérémy Bleyer, Patrick de Buhan. Yield surface approximation for lower and upper bound yield design of 3d composite frame structures. Computers and Structures, Elsevier, 2013"_ that can be found [here](https://www.researchgate.net/publication/258049118_Yield_surface_approximation_for_lower_and_upper_bound_yield_design_of_3D_composite_frame_structures).

The interaction diagram is very simple to understand. If the selected load - represented by a blue bullet in the graphics - is within the surface of the interaction diagram it means that the column can sustain the applied load. On the contrary if the load lies outside the surface, then the column will collapse under the load applied.

### 3D project view
If you have uploaded multiple columns from ETABS - see "Etabs to ACE" section - then column 3D positions are imported too and you can visualise the columns in the 3D graphics display in the bottom right panel. The selected column will be highlighted.

### Checks and data
The panel on the right gives quick summary of the checks performed. Some data relevant for the column design are also displayed: the design forces (moment design in particular are often different from moment specified in inputes), utilisation ratios and carbon figures. 

Four utilisation ratios are given. The first 3 are according to a force - N, Mx or My - and are the ratio between the current force value and the max allowable value when the two other forces are fixed. for example, considering a set (N,Mx,My), the axial load utilisation is N/Nmax where (Nmax, Mx,My) is on the surface of the interaction diagram. The fourth value is a "radial utilisation ratio" : considering the semi-infinite line starting at the point (0,0,0) and passing through the load position (N,Mx,My), this line intersects the surface at a point (Nmax, Mxmax, Mymax). The utilisation is the ratio between L and Lmax where L = dist((0,0,0),(N,Mx,My)) and Lmax = dist((0,0,0),(Nmax,Mxmax,Mymax)). This utilisation ratio gives less information about the non-used capacity of the column but has the advantage of being quicker to interpret than 3 different values.

## Etabs to ACE
Magma works developed a plugin to connect ETABS with ACE. This plugin - available in Magma Works Github - enables you to import directly your columns in the ACE interface. The plugin imports the column geometry, loads and position. The biggest strength of this plugin is to enable you to import as many load combinations as you need and avoids you the problem of finding which load combination is the worst for the column: import them all and optimise your column according to all its associated load combinations. See the section "Optimisation" for more details.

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
The capacity check is performed by calculation the 3D interaction diagram of the column cross section - see section "3D interaction diagram" above. 

# Fire design

## Temperature curve and temperature profiles

## Load combinations

## Methods

### Table method

### Isotherm 500

### Zone method

### Advanced method

# Design optimisation

## Single design optimisation

## Batch optimisation