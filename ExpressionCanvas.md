`function ExpressionBuilder()`
returns the babylon scene


`function setupKubeScene() `
contains the logic and steps to initilize the Expression Builder.


the canvas needs two cameras, 

`const camera = new FreeCamera("camera1", new Vector3(0, 5, -10), scene);`
the camera needed for 3d rendering

`const guiCamera = new FreeCamera("GUIC", new Vector3(0, 5, -10), scene);`
the camera wich renders the UI 

`guiCamera.layerMask = 0x10000000;`
Renders elements above the normal camera

steps to setup the camera mode

`camera.setTarget(Vector3.Zero());`

`camera.mode = Camera.ORTHOGRAPHIC_CAMERA;`

`var aspectRatio = engine.getAspectRatio(camera);`

`var orthoSize = 6; // Adjust this value as needed`

`camera.orthoLeft = -orthoSize * aspectRatio;`

`camera.orthoRight = orthoSize * aspectRatio;`

`camera.orthoTop = orthoSize;`

`camera.orthoBottom = -orthoSize;`

`camera.attachControl(canvasRef.current, true);`

attaches the camers to the babylon scene
`scene.activeCameras = [camera, guiCamera];`

allows both cameras to work at the same time 


`const manager = new GUI3DManager(scene);`

creates an manager object to handle 3d GUI


`manager.utilityLayer?.setRenderCamera(camera);`

sets the first camera to render the utility layer
the utility layer always renders ontop of all other layers unless there is a layermask present


`const managerExp = new ExpressionUiManeger(manager);`

creates an expression ui maneger, this object handles 3d gui events

`const rootCube = new OperatorCube(managerExp, new Vector3(0, 0, 0), "start");`

creates the rootcube wich is the start of the created expression