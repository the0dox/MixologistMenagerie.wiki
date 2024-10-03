# Drag System

[written in c-sharp] (https://learn.microsoft.com/en-us/dotnet/csharp/)

## pseudo code
 - The player drags a draggable object (ingredient basket)
   1. baskets are draggable
   2. blender is receiver 
 - draggable creates an ingredient that follows the mouse 
 - The player releases the mouse over an ingredient receiver receiver
 - the ingredient receiver tests if it can take the ingredient
   - if valid the ingredient is deposited and removed
   - if invalid: the ingredient is returned to the draggable and is removed

'''markdown comment isn't included in documentation 