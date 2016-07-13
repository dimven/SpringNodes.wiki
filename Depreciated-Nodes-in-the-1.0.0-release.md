Old Node Name | Alternative | Remarks
:-:|:-:|:-:
Active View | Doc.ActiveView | node was renamed
Object.Class | Object.Type | new built-in node
List.ShiftIndices+ | List.ShiftIndices | the built-in node has been fixed
ClosedCurve.Offset+(0.9)| N/A | merged with the base node
Geometry.SplitRecursively(Dir) | N/A | merged with the base node
List.DropLast | List.DropLastItem | from the Clockwork package
Floor-WallType.SetMaterial | FamilyType.SetCompoundLayerMaterial | from the Clockwork package
Family/Wall/ FloorType.Duplicate | ElementType.Duplicate | "ElementType.Duplicate" will be merged into Clockwork
Wall.WallType | Element.Type | from the Clockwork package
Topography.ToPolySurface(py) | Mesh.ToPolySurface | manually extract the mesh from the toposurface
Lines.Group&FixCorners | Geometry.GroupByDistance + LineLoop.Merge | functionality was split for greater versatility
Element.AddVoidCut | Element.CutGeometry | from the Clockwork package

###TO DO:
- update node documentation
