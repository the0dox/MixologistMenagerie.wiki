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


<img src="https://github.com/user-attachments/assets/1fff58a4-1c67-4fd4-93ec-edc1428e04bc" width="300" height ="300" img align ="middle">

*pictured: a finished smoothie with the draggable component follows the green cursor with a slight rotation applied to it*
