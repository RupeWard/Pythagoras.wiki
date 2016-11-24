# Main path
* pulse/scale
* extend line decorator to do dashes
* extend curve decorator to do dashes (line segment uvs)
* improve line stuff - deal with zeros, parallels, etc
* Add messaging to proof stages (with pause/resume)
* Text panel fade
* Choose whether to show edges & angle decorators
* How to decorate angles & edges
* Annotations (possible proof stage refactor - should they be objects?)
* Rationalise helper hierarchy

# Back-burner
* Centering objects (or some other way to pulse them - maybe with shader?)
* Provider requirements/validation
* Circle UVs
* Show subelements when modding (timing issue?)
* Vertex decorator as circle
* Winding order
* Skin - New buttons etc
* layering/transparency? (render queue)

# Long-range
* Selectable and user-modifiable elements
* Scripting of proof stages
---

# History

* (done) Show shear lines
* (done) Show normal line
* (done) Proof stage 0/1 cases
* (done) Destroying objects when reversing creation stages
* (done) Use triangle edge instead of creating side (proof stage)
* (done Add congruent triangles (proof stage)
* (done) Don't be so hasty to re-create subelements (including those of curves & 2D elements)
* (done) Max size for angle elements (is min side length)
* (done) Alternative sector appearance for angle decorator when 90 degrees
