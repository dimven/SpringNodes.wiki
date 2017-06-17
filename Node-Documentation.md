This page is made possible thanks to the great work of Andreas Dieckmann and the <a href="https://github.com/CAAD-RWTH/ClockworkForDynamo">Clockwork</a> package

The node description was last updated prior to Dynamo 1.0

- <a href="#beta">BETA</a>
- <a href="#core">Core</a>
- <a href="#geometry">Geometry</a>
- <a href="#lists">Lists</a>
- <a href="#misc">Misc</a>
- <a href="#revit">Revit</a>
  - <a href="#colour">Colour</a>
  - <a href="#directshape">DirectShape</a>
  - <a href="#document">Document</a>
  - <a href="#elementtypes">ElementTypes</a>
  - <a href="#familyinstances">FamilyInstances</a>
  - <a href="#forms">Forms</a>
  - <a href="#modify">Modify</a>
  - <a href="#openings">Openings</a>
  - <a href="#selection">Selection</a>
  - <a href="#topography">Topography</a>
  - <a href="#utility">Utility</a>
  - <a href="#views">Views</a>
  - <a href="#voidcuts">VoidCuts</a>
- <a href="#smartcopymon">SmartCopyMon</a>

## BETA
**<a name="list.dragdropreorder">List.DragDropReorder</a>**<br>Press and hold on an item to move it up or down the list. To confirm and close the window, select &quot;Save Order&quot;<br>*Input(s):* list, reset (bool - true)<br>*Output(s):* list<br>*Contains Python code!*<br>

## Core
**<a name="dictionary.bykeysvalues">Dictionary.ByKeysValues</a>**<br>Dictionaries are an incredibly powerful tool for making associative sets between two equal length lists. The fitst list must be of unique strings (or numbers) and will be the key and the second list will be the matching values (it can be made up of geometry, elements, even other lists)&#xD;&#xA;The search keys list will provide the coresponding value to the input key.<br>*Input(s):* keys, values, search keys<br>*Output(s):* result<br>*Contains Python code!*<br>

**<a name="filter.byclassname">Filter.ByClassName</a>**<br>Filters a list of objects by the object's class name. Note that Dynamo elements belong to different classes than their Revit counterparts. Use the Object.Class node to check an object's class.<br>*Input(s):* object(s), Class name(s)<br>*Output(s):* in, out<br>*Contains Python code!*<br>

**<a name="number.tostring">Number.ToString</a>**<br>Converts the input number(s) to string. Can process lists.<br>*Input(s):* num<br>*Output(s):* str<br>*Contains Python code!*<br>

**<a name="object.class">Object.Class</a>**<br>Gets the input object's class name. Can process lists.<br>*Input(s):* obj<br>*Output(s):* class(str), container<br>*Contains Python code!*<br>

## Geometry
**<a name="boundingbox.scale">BoundingBox.Scale</a>**<br>Scales the bounding box in three dimensions according to it's center.<br>*Input(s):* boundingBox (BoundingBox), xAmmount (double - 1), yAmmount (double - 1), zAmmount (double - 1)<br>*Output(s):* boundingBox<br>

**<a name="closedcurve.offset+">ClosedCurve.Offset+</a>**<br>Offsets a curve both ways and correctly differenciates the external and internal offset. If an offset goes beyond the curve's bounds, the result will fail and a null value will be appended instead. Also works for convex curves like arcs.<br>*Input(s):* curve, distance<br>*Output(s):* internal offset, external offset<br>

**<a name="closedcurve.offset+(0.9)">ClosedCurve.Offset+(0.9)</a>**<br>Offsets a curve both ways and correctly differenciates the external and internal offset. If an offset goes beyond the curve's bounds, the result will fail and a null value will be appended instead. Also works for convex curves like arcs.<br>*Input(s):* curve, distance<br>*Output(s):* internal offset, external offset<br>

**<a name="curve.offset+">Curve.Offset+</a>**<br>Offsets a curve towards the specified point<br>*Input(s):* curve, distance, point<br>*Output(s):* curve<br>

**<a name="curveloop.simplify">CurveLoop.Simplify</a>**<br>Attempts to simplify an open or a closed curve loop by connecting straight separate line segments into a single line.<br>*Input(s):* curve loop<br>*Output(s):* curve loop<br>

**<a name="geometry.splitrecursively">Geometry.SplitRecursively</a>**<br>Splits a surface or a solid recursively, using the resulting reduced geometry for every next split.<br>*Input(s):* geometry (Geometry), tools (var[])<br>*Output(s):* geometry<br>

**<a name="line.straightenxy">Line.StraightenXY</a>**<br>Checks a line's end points for irregularities and corrects them if they are at or below the specified margin. The default margin is 1/5000 of the curve length, which is conservative.<br>*Input(s):* line, margin (double - 5000)<br>*Output(s):* line<br>

**<a name="line.straightenz">Line.StraightenZ</a>**<br>Checks a line's end points for irregularities in  the Z axis and corrects them if they are at or below the specified margin. The default margin is 1/2000 of the curve length, which is conservative.<br>*Input(s):* line, margin (double - 5000)<br>*Output(s):* line<br>

**<a name="n-hedron.byoriginvector">N-hedron.ByOriginVector</a>**<br>Creates a multi-sided poyhedron with defined side length and total height.<br>*Input(s):* origin (Point - Point.Origin()), axis (Vector - Vector.ZAxis()), sides (int - 3), length (double - 10), height (double - 8)<br>*Output(s):* solid<br>

**<a name="point.pullontoplane">Point.PullOntoPlane</a>**<br>Pulls (projects) the point onto the input plane, following the plane normal.<br>*Input(s):* point, plane<br>*Output(s):* point<br>

**<a name="star.bycenterradiusrays">Star.ByCenterRadiusRays</a>**<br>Fun little node to create star shapes.<br>*Input(s):* NumberOfRays (int - 7), StarOrigin (Point - Point.Origin()), StarRadius (double - 5), RayPercentage (double - 55)<br>*Output(s):* PolyCurve<br>

**<a name="ln2str">Ln2Str</a>**<br>Serilize a geometry line to a string for use in Revit parameters<br>*Input(s):* line(s)<br>*Output(s):* string<br>

**<a name="pt2str">Pt2Str</a>**<br>Serilize a geometry point to a string for use in Revit parameters<br>*Input(s):* point(s)<br>*Output(s):* string<br>

**<a name="str2ln">Str2Ln</a>**<br>De-serilize a Revit parameter string into a geometric line.<br>*Input(s):* str<br>*Output(s):* line(s)<br>

**<a name="str2pt">Str2Pt</a>**<br>De-serilize a Revit parameter string into a geometric point.<br>*Input(s):* str<br>*Output(s):* point(s)<br>

## Lists
**<a name="filter.byselection">Filter.BySelection</a>**<br>Check the items that you'd like to filter in.  Unchecked items will be sent to the out list.<br>*Input(s):* list, reset<br>*Output(s):* in, out<br>*Contains Python code!*<br>

**<a name="list.dropdown">List.DropDown</a>**<br>Selects one list item by a drop-down combo box.<br>*Input(s):* list, reset (bool - true)<br>*Output(s):* selection<br>*Contains Python code!*<br>

**<a name="list.dropfirstlast">List.DropFirstLast</a>**<br>Removes the first and last items from the list<br>*Input(s):* list (var[]..[])<br>*Output(s):* list<br>

**<a name="list.droplast">List.DropLast</a>**<br>Removes the last value of the list.<br>*Input(s):* list<br>*Output(s):* list<br>

**<a name="list.everyother">List.EveryOther</a>**<br>Useful for when you want to combine an item on the list with every other item on the list. For example in list {1,2,3} , &quot;2&quot; will be paired up only with &quot;1&quot; and &quot;3&quot; and will not be paired up with itself.<br>*Input(s):* list (var[])<br>*Output(s):* lists<br>

**<a name="list.geteven">List.GetEven</a>**<br>Gets even indices from the list.<br>*Input(s):* list<br>*Output(s):* list<br>

**<a name="list.getodd">List.GetOdd</a>**<br>Gets the odd indices from the list.<br>*Input(s):* list (var[]..[])<br>*Output(s):* list<br>

**<a name="list.randomise&amp;divide">List.Randomise&amp;Divide</a>**<br>Shiffles the input list and divides it into sub-lists based on ratios(1/4 + 1/2 + 1/4 will give you three lists split accordingly) The smalest ratio will always be 1 / the list length and the largest ratio will be 1. A seed input can shuffle the list further.<br>*Input(s):* list (var[]), ratios, seed (double - 1)<br>*Output(s):* lists<br>

**<a name="list.shiftindices+">List.ShiftIndices+</a>**<br>The built in node fails if the shift number is greater than the lenght of the list. This node acts as a work-around.<br>*Input(s):* list (var[]..[]), ammount (int)<br>*Output(s):* list<br>

**<a name="list.split">List.Split</a>**<br>Splits a list at the desired length<br>*Input(s):* list (var[]), amount (int)<br>*Output(s):* list1, list2<br>

## Misc
**<a name="feet2fraction">Feet2Fraction</a>**<br>Converts a decimal foot value to a fractional foot/inch string.<br>*Input(s):* number<br>*Output(s):* fraction(str)<br>

**<a name="file.size">File.Size</a>**<br>Checks the file size. Provide a file path as a string.<br>*Input(s):* path(s)<br>*Output(s):* size<br>*Contains Python code!*<br>

**<a name="fraction2feet">Fraction2Feet</a>**<br>Converts a fractioned feet /inch string value into a decimal foot value.<br>*Input(s):* fraction<br>*Output(s):* number<br>

**<a name="math.almostequal">Math.AlmostEqual</a>**<br>Checks if a number is almost equal to a value with a specified tollerance.<br>*Input(s):* a, b, tolerance (double - 0.0001)<br>*Output(s):* bool<br>

## Revit
**<a name="collector.currentselection">Collector.CurrentSelection</a>**<br>Gets the currently selected elements. Connect a boolean switch to refresh the selection. Compatible with Revit 2016<br>*Input(s):* refresh (bool - true)<br>*Output(s):* element(s)<br>*Contains Python code!*<br>

**<a name="collector.elementsketch">Collector.ElementSketch</a>**<br>Get the actual sketch lines of a sketch based element (floor, ceiling, modified wall, etc.) . You can optionally fetch the matching model curves, however this might prove comptationally heavy on larger data sets.<br>*Input(s):* element(s), fetchModelCurves (bool - false)<br>*Output(s):* curves, model curves<br>*Contains Python code!*<br>

**<a name="collector.elementsinview">Collector.ElementsInView</a>**<br>Selects all elements visible in the input view.<br>*Input(s):* view(s)<br>*Output(s):* element(s)<br>*Contains Python code!*<br>

**<a name="collector.familyinstances">Collector.FamilyInstances</a>**<br>Collects placed family instance elements from the document that match the name. Partially mathing elements are collected as well. If no matches are found, a list of all isntance names will be output.<br>*Input(s):* instnace name(s)<br>*Output(s):* exact match, partial match<br>*Contains Python code!*<br>

**<a name="collector.familytypes">Collector.FamilyTypes</a>**<br>Collects non-system family types that fully match or partially match the provided names. If no matches are found, a list of all type names will be output.<br>*Input(s):* type name(s)<br>*Output(s):* exact match, partial match<br>*Contains Python code!*<br>

**<a name="collector.floortypes">Collector.FloorTypes</a>**<br>Collects Floor types by name.<br>*Input(s):* type name(s)<br>*Output(s):* exact match, partial match<br>*Contains Python code!*<br>

**<a name="collector.linkedinstanceelements">Collector.LinkedInstanceElements</a>**<br>Extract elements by category from the selected linked instances. The transform vector can be used to get the exact location of the elements in the local file<br>*Input(s):* link instance(s), category (Category)<br>*Output(s):* elements, transform(s)<br>*Contains Python code!*<br>

**<a name="collector.revisions">Collector.Revisions</a>**<br>Collects all revisions from a specific date.<br>*Input(s):* rev. date(s)<br>*Output(s):* matched, all revisions<br>*Contains Python code!*<br>

**<a name="collector.sheets">Collector.Sheets</a>**<br>Search for sheets by either their name or their number. Use a false boolean switch to search by number.<br>*Input(s):* name(s)/number(s), NameOrNumber (bool - true)<br>*Output(s):* exact match, partial match<br>*Contains Python code!*<br>

**<a name="collector.views">Collector.Views</a>**<br>Search for views based on naming. You can choose to either include or exclude schedules. Use the sheet collector for sheets.<br>*Input(s):* name(s), IncludeSheets (bool - false)<br>*Output(s):* exact match, partial match<br>*Contains Python code!*<br>

**<a name="collector.walltypes">Collector.WallTypes</a>**<br>Collects wall types by name.<br>*Input(s):* type name(s)<br>*Output(s):* exact match, partial match<br>*Contains Python code!*<br>

### Colour
**<a name="color2decimal">Color2Decimal</a>**<br>Converts a Dynamo colour its Revit equivalent  decimal value.<br>*Input(s):* color<br>*Output(s):* decimal<br>

**<a name="decimal2color">Decimal2Color</a>**<br>Converts a revit colour decimal value to its Dynamo equivalent.<br>*Input(s):* decimal<br>*Output(s):* color<br>

### DirectShape
**<a name="directshape.bygeometry">DirectShape.ByGeometry</a>**<br>Convert the input geometry to DirectShape element inside the Revit document.  It supports solids or surfaces.It is based on an alternative process that uses a SAT import and can produce smooth surfaces. Each created DS will have a unique type. Make sure that each input geometry has a unique name. You can either feed a single category for all geometries or a unique category for each geometry - the node's lacing is set to longest by default.<br>*Input(s):* geometry, category (var[]..[] - Category.ByName("OST_GenericModel")), name<br>*Output(s):* DirectShape<br>*Contains Python code!*<br>

**<a name="directshape.transform">DirectShape.Transform</a>**<br>Copy the input DirectShape element with the help of a translation vector, similarly to the Geometry.Translate node. This method should prove much faster than Element.Copy<br>*Input(s):* direct shape, vector(s)<br>*Output(s):* direct shape(s)<br>*Contains Python code!*<br>

### Document
**<a name="doc.deleteelements">Doc.DeleteElements</a>**<br>Attempts to delete the input revit elements and returns the number of successfully deleted elements. Carefully observe the deleted elements count. It may be greater than the input list because hosted elements or tags will be deleted as well.<br>*Input(s):* element(s)<br>*Output(s):* count, ids(str)<br>*Contains Python code!*<br>

### ElementTypes
**<a name="familytype.duplicate">FamilyType.Duplicate</a>**<br>Create duplicate family types with the specified name. If the type exists, it is called.<br>*Input(s):* family type, name(s)<br>*Output(s):* new type(s)<br>*Contains Python code!*<br>

**<a name="floor-walltype.setmaterial">Floor-WallType.SetMaterial</a>**<br>Sets a new material to the structural core of the provided floor and wall types.<br>*Input(s):* floor/wall type(s), material (Material)<br>*Output(s):* success?<br>*Contains Python code!*<br>

**<a name="floortype.duplicate">FloorType.Duplicate</a>**<br>Attemts to create duplicate floor types. If the floor type exists, it is appended to the end. Sets only the structural width of the floor. The width must be in feet.<br>*Input(s):* floor type, name(s), width(s)InFeet<br>*Output(s):* FloorType<br>*Contains Python code!*<br>

**<a name="wall.walltype">Wall.WallType</a>**<br>Queries the wall type of the input wall. Works for types from linked documents as well.<br>*Input(s):* wall(s)<br>*Output(s):* WallType<br>*Contains Python code!*<br>

**<a name="walltype.duplicate">WallType.Duplicate</a>**<br>Attemts to create duplicate wall types. If the wall type exists, it is appended to the end. Sets only the structural width of the wall. The width must be in feet.<br>*Input(s):* wall type, name(s), width(s)InFeet<br>*Output(s):* WallType<br>*Contains Python code!*<br>

### FamilyInstances
**<a name="familyinstance.bygeometry">FamilyInstance.ByGeometry</a>**<br>You must provide a valid family template path that will be used for all input geometry objects. The project units(and not the templates) will be used to determine the size of the output geometry.&#xD;&#xA;The provided category will be used only if the family template supports it. If not, the default template category will be used instead.&#xD;&#xA;Likewise, the family material(provided as a string) will be set only if a material with that name exists in the template. If not, the default material will be used instead (&quot;By Category&quot;).&#xD;&#xA;For void cuts, the material settings will be ignored.&#xD;&#xA;The Subcategory name is an optional input. If you'd like to skip assigning a Subcategory to any new instance, simply use null.&#xD;&#xA;The node expects a unique family name for each geometry object. The rest of the input lists will be processed as if the node lacing is set to longest.<br>*Input(s):* geometry, family template path, family name, category (var[]..[] - Category.ByName("OST_GenericModel")), material_name (var[]..[] - null), isVoid (var[]..[] - false), subcategory_name (var[]..[] - null)<br>*Output(s):* instance, family<br>*Contains Python code!*<br>

**<a name="familyinstance.rotation">FamilyInstance.Rotation</a>**<br>Fetches the angle of rotation around the insertion point of a point based element. The angle is always measured counter-clockwise.<br>*Input(s):* element(s)<br>*Output(s):* angle<br>*Contains Python code!*<br>

**<a name="hostedinstance.bypoints">HostedInstance.ByPoints</a>**<br>Creates hosted family instances(doors/windows) at the specified points. You can feed either a single family type or a unique type for each instance.<br>*Input(s):* host(s), type(s), point(s)<br>*Output(s):* FamilyInstance<br>*Contains Python code!*<br>

### Forms
**<a name="form.bygeometry">Form.ByGeometry</a>**<br>Convert the input geometry to a Revit Form object. Forms can exist only in the family environment. You can convert complicated solids or surfaces directly into forms. A form can act as a void. Provide either one true boolean value to convert a form into a void. The node's lacing is set to longest by default.<br>*Input(s):* geometry, isVoid (var[]..[] - false)<br>*Output(s):* Form<br>*Contains Python code!*<br>

### Modify
**<a name="element.copy">Element.Copy</a>**<br>Copy the input Revit elements with the help of a translation vector, similarly to the Geometry.Translate node.<br>*Input(s):* element(s), vector(s)<br>*Output(s):* element(s)<br>*Contains Python code!*<br>

**<a name="element.setlocation">Element.SetLocation</a>**<br>Attempts to modify the location of the input element. This can effectively add as a move comand in Revit. Works for both line based and point based elements.<br>*Input(s):* element(s), location(s)<br>*Output(s):* element(s)<br>*Contains Python code!*<br>

### Openings
**<a name="flooropening.bycurves">FloorOpening.ByCurves</a>**<br>Create hosted floor opeinngs through the input floors. The second input is a list of sub-lists of the boundary curves.<br>*Input(s):* host floor(s), CurveSublists [][]<br>*Output(s):* Opening<br>*Contains Python code!*<br>

**<a name="shaft.bycurves">Shaft.ByCurves</a>**<br>Creates a shaft opening. The top level MUST be higher than the base level for a successful execution. You can either provide one base and top level for all shafts or have unique levels for each shaft instance.<br>*Input(s):* CurveSublists [][], base level(s), top level(s)<br>*Output(s):* Opening<br>*Contains Python code!*<br>

### Selection
**<a name="select edges">Select Edges</a>**<br>Select multiple edges from inside the Revit UI. Be sure to press &quot;Finish&quot; once done. You can use a Boolean toggle to refresh your selection.<br>*Input(s):* refresh (bool - true)<br>*Output(s):* edges<br>*Contains Python code!*<br>

**<a name="select linked element">Select Linked Element</a>**<br>Select the linked instance first, followed by the element. If your selection fails, just press escape.&#xD;&#xA;To refresh the node, connect a boolean switch node.<br>*Input(s):* refresh (bool - true)<br>*Output(s):* element<br>*Contains Python code!*<br>

**<a name="select linked elements">Select Linked Elements</a>**<br>Select the linked instance first, followed by the elements. To finish the selection, press Finish. If your selection fails, just press escape or Cancel.&#xD;&#xA;To refresh the node, connect a boolean switch node.<br>*Input(s):* refresh (bool - true)<br>*Output(s):* element(s)<br>*Contains Python code!*<br>

**<a name="select linked face">Select Linked Face</a>**<br>Select the linked instance first, followed by the face. If your selection fails, just press escape.&#xD;&#xA;To refresh the node, connect a boolean switch node.<br>*Input(s):* refresh (bool - true)<br>*Output(s):* surface<br>*Contains Python code!*<br>

**<a name="selectinrevit">SelectInRevit</a>**<br>Selects the input elements in Revit. Works with Revit 2016.<br>*Input(s):* element(s), reset (bool - true;)<br>*Output(s):* success?<br>*Contains Python code!*<br>

### Topography
**<a name="topography.topolysurface">Topography.ToPolySurface</a>**<br>Optimized algorithm for converting topographies into polysurfaces. Tested with topographies containing up to 40 000 points. &#xD;&#xA;Warning conversions of such mangitudes consume a lot of resources and are sub-optimal. Ensure that you have plenty at least 8GB of ram and patience before attempting such a conversion, otherwise your Dynamo and Revit instances may crash.<br>*Input(s):* topography (Topography)<br>*Output(s):* polysurface<br>

### Utility
**<a name="beams.fixextents">Beams.FixExtents</a>**<br>Detects all beams from the input list with broken extents(actual length - cut length &lt;  margin) and attemts to correct them.<br>*Input(s):* beams, margin<br>*Output(s):* result<br>*Contains Python code!*<br>

**<a name="errorreport.parse">ErrorReport.Parse</a>**<br>Process a Revit error report (HTML file) and extract the error types, all affected elements and the total number of errors. If you are executing from a document different than the one the error report belongs to, be sure to set &quot;fetch_elements&quot; to false.<br>*Input(s):* report, fetch_elements (bool - true)<br>*Output(s):* error messages, affected elements, unique errors, number of errors<br>*Contains Python code!*<br>

**<a name="filter.bycategoryname">Filter.ByCategoryName</a>**<br>Filters the input elements by their category name. You can input multiple category names.<br>*Input(s):* element(s), category name(s)<br>*Output(s):* in, out<br>*Contains Python code!*<br>

**<a name="interferencecheck.parse">InterferenceCheck.Parse</a>**<br>Process a Revit interference check (HTML file) and extract the interference categories, all affected elements and the total number of clashes. If you are executing from a document different than the one the error report belongs to, be sure to set &quot;fetch_elements&quot; to false.<br>*Input(s):* report, fetch_elements (bool - true)<br>*Output(s):* clash categories, affected elements, unique cases, number of clashes<br>*Contains Python code!*<br>

**<a name="lines.group&amp;fixcorners">Lines.Group&amp;FixCorners</a>**<br>Groups unconnected lines into sub-lists by margin(the maximum distance between endpoints) and attempts to create clean corner connections between them. Built on top of the Group curves node found in archi-lab.net.<br>*Input(s):* lines, margin<br>*Output(s):* lines(original order), lines(grouped)<br>*Contains Python code!*<br>

### Views
**<a name="active view">Active View</a>**<br>Selects the current document's active view. Supports more view types<br>*Output(s):* View<br>*Contains Python code!*<br>

**<a name="sheet.views+">Sheet.Views+</a>**<br>Extracts all views placed on the input sheet(s).  Will be depreciated once the bult in node works with all plan types.<br>*Input(s):* sheet(s)<br>*Output(s):* view(s)<br>*Contains Python code!*<br>

**<a name="viewset.byviewsname">ViewSet.ByViewsName</a>**<br>Creates a set of views(or sheets) for printing. If the set exists, set Overwrite to true to replace it.<br>*Input(s):* views, set name, Overwrite (bool - false)<br>*Output(s):* result<br>*Contains Python code!*<br>

### VoidCuts
**<a name="element.addvoidcut">Element.AddVoidCut</a>**<br>Accepts single or list inputs. If an element that can be cut and a family that can act as a void cutting entity are provided, the element will be cut. Please make sure that the geometries of the elements actually cut. Otherwise an empty cut will be created that may impede the performance of your file. Add void cuts sparcely because they affect the size of your project.<br>*Input(s):* element(s)ToBeCut, cuttingElement(s)<br>*Output(s):* result<br>*Contains Python code!*<br>

**<a name="element.iscut">Element.IsCut</a>**<br>Tests if the element is being cut by any void instances. If any cuts exist all cutting elements will be provided.<br>*Input(s):* element(s)<br>*Output(s):* bool, cuts<br>*Contains Python code!*<br>

**<a name="element.iscutting">Element.IsCutting</a>**<br>Tests if the input element (or elements) is a void cut and if it is cutting any elements. In such cases, the cut elements will be provided.<br>*Input(s):* element(s)<br>*Output(s):* bool, cut elements<br>*Contains Python code!*<br>

**<a name="element.removevoidcut">Element.RemoveVoidCut</a>**<br>Removes the void cut between the input elements, if such exists.<br>*Input(s):* element(s)BeingCut, cuttingElement(s)<br>*Output(s):* result<br>*Contains Python code!*<br>

## SmartCopyMon
**<a name="fn.elementsofcategory">Fn.ElementsOfCategory</a>**<br>Same as the built in &quot;All Elements of Category&quot; but can act as a function object.<br>*Input(s):* category<br>*Output(s):* elements<br>

**<a name="input.wait">Input.Wait</a>**<br>Waits for all inputs to be completed before continuing the execution process.Part of the SmartCopyMon workflow.<br>*Input(s):* WaitForMe, Output<br>*Output(s):* Output<br>

**<a name="nullallindicesof">NullAllIndicesOf</a>**<br>list all of the indices of a list that match the specified value. Capable of handling null values, part of the SmartCopyMonitor workflow.<br>*Input(s):* list, value<br>*Output(s):* indices<br>

**<a name="nullgetparameter">NullGetParameter</a>**<br>Similar to the built in node.Capable of handling null values, part of the SmartCopyMonitor workflow.<br>*Input(s):* element, parameter<br>*Output(s):* value<br>

**<a name="nullindexof">NullIndexOf</a>**<br>Similar to the bult-in node but provides a null value instead of -1 of failure. Part of the SmartCopyMonitor workflow.<br>*Input(s):* list, element<br>*Output(s):* index<br>

**<a name="nullreorder">NullReorder</a>**<br>Simiar to the built-in function with the difference that it can handle null indices. Part of the SmartCopyMonitor workflow.<br>*Input(s):* list, indices<br>*Output(s):* list<br>

**<a name="nullsetdifference">NullSetDifference</a>**<br>Similar to the built in node, with a built-in safety for null values. Part of the SmartCopyMonitor workflow.<br>*Input(s):* list1, list2<br>*Output(s):* list<br>

**<a name="nullsetparameter">NullSetParameter</a>**<br>Similar to the built-in function but with the ability to handle null values. Part of the SmartCopyMon workflow.<br>*Input(s):* element, parameter, value<br>*Output(s):* element<br>