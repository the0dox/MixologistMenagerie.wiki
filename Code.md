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
```markdown comment isn't included in documentation 

draggable Code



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

    // called when drag first starts
    public void OnBeginDrag(PointerEventData eventData)
    {
        OnPickup();
    }

    // called when the object is let go
    public void OnEndDrag(PointerEventData eventData)
    {
        OnDrop();
        if(eventData.pointerCurrentRaycast.gameObject != null && eventData.pointerCurrentRaycast.gameObject.TryGetComponent(out DragReciever _dragTarget))
        {
            _dragTarget.RecieveObject(this);
        }
        else
        {
            Return();
        }
        Debug.Log($"dragged onto {eventData.pointerCurrentRaycast.gameObject}", eventData.pointerCurrentRaycast.gameObject);
    }