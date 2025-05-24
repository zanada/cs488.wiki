## Implementation

### Collision
In my original proposal, the method I outlined for collisions between particle and meshes was the same as continuous collision detection outline in lectures. While this works for static meshes, it fails when the both the mesh and the particle are moving.


Instead I use discrete method of collision detection where particles have some size and a collision is detected when the sphere of the particle intersects with a triangle (similar to particle-particle collisions in A3). A sphere-triangle collision is detected by finding the closest point on the triangle to the sphere and checking if the distance is less than the sphere's radius. The code used to find the closest point on the sphere was taken from Ericson (2005). (**SEE "// PROJECT: particle collision"**)

To avoid objects moving completely past each other within a step, the maximum distance that a particle can move is limited to its radius. This alone would max the maximum speed very slow, as such multi-stepping is implemented. For each step of the simulation, `n` substeps are taken with a time step of size `deltaT/n`. (**SEE "// PROJECT: Substepping"**)

Testing every particle against every triangle is very slow, so I made use of the SAH-BVH. I implemented testing a sphere against an AABB and traversed the intersected AABBs. Every intersecting BVH node is traversed and all intersections are returned. (**SEE "//PROJECT: bvh intersect"**)

The following shows the extreme decrease in average time per frame to calculate the physics of softbodies in the tetris scene using brute force.
<img width="355" alt="optData" src="https://github.com/user-attachments/assets/c30a08e1-cfb6-458a-aa95-101a6624b58a" />

### Spring
The spring used to pull particles, $x$, towards a particular point, $g$, is the same as in Muller et al. (2005) and includes damping. Expressing their integration scheme as a force, I use:
$pullForce = stiffness * (g - x) \frac{m}{h^2}$ (where $h$ is the timestep). The `stiffness` parameter of a softbody determines how quickly particles approach their goal positions.

The spring must be damped for the particle to come to a rest. To avoid the damping greatly slowing down gravity, a damping force is applied in the opposite direction to velocity, minus the relative movement between the particle and its goal position. Damping is controlled by the `springDamp` parameter(**SEE "//PROJECT: spring"**)

The particles and goal positions of soft bodies can be visualized when `showVertices` is true. This does reduce performance dramatically. (**SEE: "//PROJECT: debug spheres"**)

### Shape Matching
The main implementation of soft bodies, using the techniques outline by Muller et al. (2005). Objects are represented by independent particles that are pulled towards their original shape.

While I described the basic shape matching in my proposal, the final project uses quadradic deformation shape matching, which makes objects less rigid. The goal position of a particle (relative to the center of mass) is given by: $g = \beta A + (1-\beta)R$. Where $A$ is a quadratic transformation and $R$ is a rotation to the original position. $\beta$ (see `quadWeight`) is a parameter that controls how much the softbody can deform. (**SEE "//PROJECT: shape matching"**)

Calculating $R$ does require matrix square root and thus diagonalization. Code for finding the diagonal of a matrix was taken from an online source (see references)


### Softbody Mesh
Softbodies can be given a `.obj` file path to load from. Upon loading, a particle is created for each unqiue vertex and the triangles it connects to is stored. (**SEE: "//PROJECT: load mesh"**)

To update the mesh after the particles move, the corresponding triangles are updated to match the particle position. To calculate the shading normals for each vertex, the normalized weighted sum of the surrounding face normals is used. The normals are weighted not by area, but by the cross product of edges, which is proportional to area and easier to compute. (**SEE: "//PROJECT: update normals"**)

### Coloured glass material
The jelly appearance is achieved by treating it as a coloured glass material. For meshes with this material, we shade it like regular glass, but tint the final colour by the colour of the glass. (**SEE: "//PROJECT: Tint Glass to material colour"**)

### Dragging
Dragging is acomplished by casting a ray towards the mouse position. If a softbody is hit, the clostest particle is dragged by setting its spring goal position to the mouse position. 
While dragging works well for stiff objects, for a low `stiffness`, they are less dragged and more stretched.
(**SEE: "//PROJECT: Dragging"**)

### Mesh Transformation
Transformation of meshes implemented for scale, translate and rotate, which makes it relatively easy to set up scenes. //(**SEE: "//PROJECT: Transformations"**)

### Performance
Despite the SAH-BVH drastically improving the time it takes to raytrace and find collisions, scenes with many glassy objects can be very slow. As such scenes like the main Tetris scene run at non-interactive rates.

### Post-processing
For scenes that do not run at interactive rates, I create videos from the frames to play them back at a normal rate. Frames are stored as images and then they are stitched together with ffmpeg.

# Objectives
1. Particles collide with triangle meshes
2. Particles can be pulled towards a point with a spring.
3. The particles of a body are matched to their original shape, and are pulled towards the matched
positions
4. Soft body can be loaded from .obj file and its mesh updates to match its particles.
5. Tetris pieces have ”jelly” translucent appearance.
6. Right click drags objects with spring
7. Set up Tetris scene with various pieces falling into thin container

# References
* Ericson, C. (2005). Real-Time Colli]
sion Detection. Basic Primitive Tests (pp. 165-166, 167-168). *Morgan Kaufmann*
* Muller, M., Heidelberger, B., Teschner, M., & Gross, M. (2005). Meshless deformations based on shape matching. ACM SIGGRAPH 2005 Papers. https://doi.org/10.1145/1186822.10732163
* Environment map `pisa.hdr` from University of Souther California, https://vgl.ict.usc.edu/Data/HighResProbes/
* Diagonalization code https://stackoverflow.com/questions/4372224/fast-method-for-computing-3x3-symmetric-matrix-spectral-decomposition## Implementation

### Collision
In my original proposal, the method I outlined for collisions between particle and meshes was the same as continuous collision detection outline in lectures. While this works for static meshes, it fails when the both the mesh and the particle are moving.


Instead I use discrete method of collision detection where particles have some size and a collision is detected when the sphere of the particle intersects with a triangle (similar to particle-particle collisions in A3). A sphere-triangle collision is detected by finding the closest point on the triangle to the sphere and checking if the distance is less than the sphere's radius. The code used to find the closest point on the sphere was taken from Ericson (2005). (**SEE "// PROJECT: particle collision"**)

To avoid objects moving completely past each other within a step, the maximum distance that a particle can move is limited to its radius. This alone would max the maximum speed very slow, as such multi-stepping is implemented. For each step of the simulation, `n` substeps are taken with a time step of size `deltaT/n`. (**SEE "// PROJECT: Substepping"**)

Testing every particle against every triangle is very slow, so I made use of the SAH-BVH. I implemented testing a sphere against an AABB and traversed the intersected AABBs. Every intersecting BVH node is traversed and all intersections are returned. (**SEE "//PROJECT: bvh intersect"**)

The following shows the extreme decrease in average time per frame to calculate the physics of softbodies in the tetris scene using brute force.
<img src="optData.png" alt="data" width="250"/>

### Spring
The spring used to pull particles, $x$, towards a particular point, $g$, is the same as in Muller et al. (2005) and includes damping. Expressing their integration scheme as a force, I use:
$pullForce = stiffness * (g - x) \frac{m}{h^2}$ (where $h$ is the timestep). The `stiffness` parameter of a softbody determines how quickly particles approach their goal positions.

The spring must be damped for the particle to come to a rest. To avoid the damping greatly slowing down gravity, a damping force is applied in the opposite direction to velocity, minus the relative movement between the particle and its goal position. Damping is controlled by the `springDamp` parameter(**SEE "//PROJECT: spring"**)

The particles and goal positions of soft bodies can be visualized when `showVertices` is true. This does reduce performance dramatically. (**SEE: "//PROJECT: debug spheres"**)

### Shape Matching
The main implementation of soft bodies, using the techniques outline by Muller et al. (2005). Objects are represented by independent particles that are pulled towards their original shape.

While I described the basic shape matching in my proposal, the final project uses quadradic deformation shape matching, which makes objects less rigid. The goal position of a particle (relative to the center of mass) is given by: $g = \beta A + (1-\beta)R$. Where $A$ is a quadratic transformation and $R$ is a rotation to the original position. $\beta$ (see `quadWeight`) is a parameter that controls how much the softbody can deform. (**SEE "//PROJECT: shape matching"**)

Calculating $R$ does require matrix square root and thus diagonalization. Code for finding the diagonal of a matrix was taken from an online source (see references)


### Softbody Mesh
Softbodies can be given a `.obj` file path to load from. Upon loading, a particle is created for each unqiue vertex and the triangles it connects to is stored. (**SEE: "//PROJECT: load mesh"**)

To update the mesh after the particles move, the corresponding triangles are updated to match the particle position. To calculate the shading normals for each vertex, the normalized weighted sum of the surrounding face normals is used. The normals are weighted not by area, but by the cross product of edges, which is proportional to area and easier to compute. (**SEE: "//PROJECT: update normals"**)

### Coloured glass material
The jelly appearance is achieved by treating it as a coloured glass material. For meshes with this material, we shade it like regular glass, but tint the final colour by the colour of the glass. (**SEE: "//PROJECT: Tint Glass to material colour"**)

### Dragging
Dragging is acomplished by casting a ray towards the mouse position. If a softbody is hit, the clostest particle is dragged by setting its spring goal position to the mouse position. 
While dragging works well for stiff objects, for a low `stiffness`, they are less dragged and more stretched.
(**SEE: "//PROJECT: Dragging"**)

### Mesh Transformation
Transformation of meshes implemented for scale, translate and rotate, which makes it relatively easy to set up scenes. //(**SEE: "//PROJECT: Transformations"**)

### Performance
Despite the SAH-BVH drastically improving the time it takes to raytrace and find collisions, scenes with many glassy objects can be very slow. As such scenes like the main Tetris scene run at non-interactive rates.

### Post-processing
For scenes that do not run at interactive rates, I create videos from the frames to play them back at a normal rate. Frames are stored as images and then they are stitched together with ffmpeg.

# Objectives
1. Particles collide with triangle meshes
2. Particles can be pulled towards a point with a spring.
3. The particles of a body are matched to their original shape, and are pulled towards the matched
positions
4. Soft body can be loaded from .obj file and its mesh updates to match its particles.
5. Tetris pieces have ”jelly” translucent appearance.
6. Right click drags objects with spring
7. Set up Tetris scene with various pieces falling into thin container

# References
* Ericson, C. (2005). Real-Time Collision Detection. Basic Primitive Tests (pp. 165-166, 167-168). *Morgan Kaufmann*
* Muller, M., Heidelberger, B., Teschner, M., & Gross, M. (2005). Meshless deformations based on shape matching. ACM SIGGRAPH 2005 Papers. https://doi.org/10.1145/1186822.10732163
* Environment map `pisa.hdr` from University of Souther California, https://vgl.ict.usc.edu/Data/HighResProbes/
* Diagonalization code https://stackoverflow.com/questions/4372224/fast-method-for-computing-3x3-symmetric-matrix-spectral-decomposition