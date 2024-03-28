# Live Coding / BP Corruption
> This info is based on what people told me.
### Cases:
* In cases when Details/Hierarchy have nothing in them
* When C++ Variables for Subobjects/Components, on usage, contain `nullptr`, though in constructor everything works just fine.

### In `Live Coding` settings those are main two BP corrupting fellas:
* Enable Reinstancing.
* Automatically Compile Newly Added C++ Classes.

### Solutions:
* Reparenting the BP.
* Deleting corrupted components from C++, compiling, and then adding then and recompiling again.
------------------------

# Nodes might contain additional info that they might not show
> This info is based on my personal experience.
* For me, it happened with GameplayTags.

### Causes:
* Renaming of the Tags seems to cause something like this.

### Solutions:
* In Such case you need to simply recreate the node.
------------------------

# PhysicsConstraint doesn't work.
> This info is based on my personal experience.
* This is stupid, or I'm stupid, I don't know.

### Cases:
* When the driver doesn't have any collision enabled.
* When the driver doesn't have any MESH for collision to even exist.

### Relates to:
* When you want a physical object to be constrained to a static one.

### Solutions:
* Enable collision.
------------------------

# Something doesn't compile when you try to declare your own USTRUCT or whatever UE related.
> This info is based on my personal experience.
* YOU FORGOT HOW UNREAL HEADER TOOL WORKS YOU DUM DUM!!!!!!!!!!!!!!!

### Solutions:
* After all the includes, add this: `#include "<ThisHeaderName>.generated.h"`

------------------------

# Datetime doesn't offset when you add +n days/whatever.
> This info is based on my personal experience.
* DateTime(CurrentTime) + DateTime(7 days) doesn't work in BP.
* DateTime(CurrentTime) + Timespan(7 days) works.

### Solutions:
* Use DateTime + Timespan.

