

`export interface CubeBase`
interface name


`deleteMesh(): void;`
Used to delete the model attached to the class

`  deleteExpression(): void;`
Used to delete the contained expression.

  `getText(): string;`
returns the text assigned to the Cube

  `setText(txt: string): void;`
Sets a new text to the Cube
  `updateColor(mat?: Material): void;`
Sets a given colour to the Cube,
Materials can be passed as an argument, but are optional

  `getPosition(): Vector3;`
returns the 3d position of the cube, within the scene it is located in.

  `getModel(): Mesh;`
returns the mesh

  `getSlots(): CubeSlots;`
returns the CubeSlots class
Cubeslots are sides/directions wich can be used to assign subexpressions to the current Cube

  `getCubeType(): CubeType;`
Returns the CubeType
This can be An operand or an operator Type

  `assignExpression(output: CubeBase, dir: Direction): void;`
Assigns a new sub expression to the selected cube

  `hasSubOperator(): boolean;`
Used to check if an cube already has an Subexpression

  `setParent(kubes: Cube): void;`
Sets another cube as this cubes parent, thus creating a link to eachother