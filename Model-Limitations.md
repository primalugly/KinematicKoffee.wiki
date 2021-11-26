**BEDROCK MODELS BEING CREATED IN BLOCK BENCH FOR KINEMATIC KOFFEE CANNOT:**
- Use Per-face UV
- Have a texture size that is not a power of 16
- Have bones that relative to their pivot include blocks that span more than 24 voxels in the X/Y/Z
- Have cubes with:
- - More than 1 rotation in any given axis
- - Have a rotation that is not a multiple of 22.5
- - Have a rotation greater than 45° or less than -45°
- - Have size values that are not whole numbers


- Bones **CAN** have rotations without limits