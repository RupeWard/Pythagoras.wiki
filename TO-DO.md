# Main path
* remove spaces from object names
* shear square - delete internal shear stage & test, then enable change direction
* shear square - add guideline and (direction-dependent) annotations 
* edge identifier for shear parallelogram stage
* shear parallelogram - complex stage.  
* complex proof stage base class (when ready, extracting generic parts from shear square & parallelogram)
* extend line decorator to do dashes
* extend curve decorator to do dashes (line segment uvs)
* Add messaging to proof stages (with pause/resume)
* Text panel fade
* How to decorate angles & edges
* Annotations (possible proof stage refactor - should they be objects?)

# Back-burner
* Rationalise helper hierarchy
* improve line stuff - deal with zeros, parallels, etc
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

* (done) pulse/scale
* (done) Choose whether to show edges & angle decorators
* (done) Show shear lines
* (done) Show normal line
* (done) Proof stage 0/1 cases
* (done) Destroying objects when reversing creation stages
* (done) Use triangle edge instead of creating side (proof stage)
* (done Add congruent triangles (proof stage)
* (done) Don't be so hasty to re-create subelements (including those of curves & 2D elements)
* (done) Max size for angle elements (is min side length)
* (done) Alternative sector appearance for angle decorator when 90 degrees
