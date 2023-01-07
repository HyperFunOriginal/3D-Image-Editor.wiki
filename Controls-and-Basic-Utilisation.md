## Controls:

### Screen Controls:
- Pan Screen: Hold right-click while not above node.
- Zoom: Middle scroll wheel.

### Node Controls:
- Select a node: Right-click while hovering over a node.
- Edit node: Left click on a field.
- Delete node: Hold right-click on a node, then press delete or backspace.
- Duplicate node: Middle-click a node.

## Use and Principle

3D Image Editor as of yet runs on a node-based system where a node is connected to other nodes, and information is passed along through connections.

A node waits until all of its inputs are ready before execution, upon clicking the run button.

As such, running a sketch with too many nodes may consume large quantities of VRAM (Potentially GBs) on your system, as the intermediate textures are stored at full fidelity.

To simplify the explanation of future articles, below are a list of definitions and conventions:
- Start node: A node with no inputs and runs immediately upon running the sketch. (E.g. 3D UVs node)
- Connection: A link between the output of a node to the input of another node.
- UV(s): A coordinate in 3D space (xyz or rθφ) that is used to sample from a texture or generation method (E.g. Perlin noise), stored in textures in the RGB channels. (from -1 to 1 inclusive).
- Tile(-able): To (cause to) be able to be repeated seamlessly beyond the extent of the texture.
- coordinates (image): Location on image to sample from, corresponds to a 3D position.

To get started, simply connect the '3D UV' node to the save image node. Enter a resolution of your UV coordinate 'image' in terms of the side lengths of the 3D image (For example a resolution of 256 implies 256x256x256, which is formatted to a single 4096² 2D image). Under the save image node, enter a filename of choice and click run on the bottom left-hand corner.

Once the image has been saved (to the Images folder within the application executable directory), you will be able to see an image that corresponds to the coordinates within 3D space, in RGB.

Note that exported files cannot represent colours below 0.0 or above 1.0. To do so, utilise the built-in mathematical nodes to compress it to said range.