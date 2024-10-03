# Draggable


A simple component that is used for objects the player can drag with their mouse

## pseudo code
 - The player drags a draggable object (ingredient basket)
   1. baskets are draggable
   2. blender is receiver 
 - ~~draggable creates an ingredient that follows the mouse~~ **this functionality has been moved to a new script** [Box Behavior](#Box-Behavior) 

 - The player releases the mouse over an ingredient receiver receiver
 - the ingredient receiver tests if it can take the ingredient
   - if valid the ingredient is deposited and removed
   - if invalid: the ingredient is returned to the draggable and is removed

## code example

### Pickup

the following is the code that is called whenever a draggable object is dragged by the player. this is called by the unity IDraggable interface and thus only works in 2D

```cs

    public void OnPickup()
    {
        StopAllCoroutines();
        AudioManager.PlaySound(_pickUpSound, transform.position);
        _dragged = true;
        _body.simulated = false;
        _body.totalTorque = 0;
        _body.totalForce = Vector2.zero;
        originalPosition = transform.position;
    }
```

once dragged has been set to true the item will begin smoothing tracking the mouse position

```cs
    // called every frame
    public void FixedUpdate()
    {
        if(_dragged)
        {
            transform.position = Vector2.Lerp(transform.position, _targetPosition, Time.fixedDeltaTime * _speed);
            transform.rotation = Quaternion.Lerp(transform.rotation, Quaternion.identity, Time.deltaTime * _speed); 
        }
    }
```

` bool _dragged = false `

<img src="https://github.com/user-attachments/assets/1fff58a4-1c67-4fd4-93ec-edc1428e04bc" width="300" height="300" align="center">

>pictured: a finished smoothie with the draggable component follows the green cursor with a slight rotation applied to it

Objects with Draggable 
| name | can be picked up: | can be deposited to: |
| --- | --- | --- |
| ingredient | basket | blender |
| smoothie | blender | customer |

# Box Behavior

A behavior specifically for the ingredient baskets where the player can create new ingredients.
**Boxes have unlimited capacity at the moment**

[File](https://github.com/the0dox/MixologistMenagerie/blob/main/Assets/Alexander/Scripts/BoxBehavior.cs)

## pseudo code
 - The player drags over an ingredient box
 - the basket creates an ingredient of the corresponding type
 - the newly created ingredient is set as the new drag target

## code example

## Begin Drag
```cs
 // create an instance and begin dragging it
    public void OnBeginDrag(PointerEventData eventData)
    {
        DialougeManager.CreateExplosion(transform.position);
        _active = Instantiate(_prefab).GetComponent<Draggable>();
        _active.transform.position = transform.position;
        _active.OnBeginDrag(eventData);
    }
```
>When this object is dragged a new ingredient is spawned 


![image](https://github.com/user-attachments/assets/0c8a959d-a3d1-4b4c-a9c5-9a73f65c1e80)

>pictured: a fireflake box spawns a new fire flake ingredient when dragged on by the cursor 

