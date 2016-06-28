Node name | Alternative
:---:|:---:
Object.Class|Object.Type (built-in)
List.ShiftIndices+|List.ShiftIndices (fixed)
ClosedCurve.Offset+(0.9)| N/A (merged)
List.DropLast|List.DropLastItem (Clockwork)
FamilyInstance.Rotation|Element.Location (Clockwork)
Floor-WallType.SetMaterial|FamilyType.SetCompoundLayerMaterial (Clockwork)
Family/Wall/FloorType.Duplicate|ElementType.Duplicate (Clockwork)
Wall.WallType | Element.Type (Clockwork)
Topography.ToPolySurface(py) | Mesh.ToPolySurface (manually convert topo to mesh)

###TO DO:

- Standardize node categories
- fix "FamilyType.Duplicate" (class FamilySymbol was renamed to FamilyType) or roll into Cw.
- clean up "Floor-WallType.SetMaterial" (pad materials list) or roll into Cw.
- Remove rvt dependencies from FilterByClass
- Enable threading for meshToPS
- Split Group & fix lines node into two nodes