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

###TO DO:

- Standardize node categories
- define inputs for "Curve.Offset+"
- fix "FamilyType.Duplicate" (class FamilySymbol was renamed to FamilyType)
- clean up "Floor-WallType.SetMaterial" (pad materials list)
- "Element.AddVoidCut" works in cross-product mode only. Add lacing options.