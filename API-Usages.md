### ClonesManager.IsClone()
Will return true if this is a cloned project, else false.  
Here's a example usage:  
```
// This should be editor only
#if UNITY_EDITOR
using UnityEngine;
using ParrelSync;

public class ParrelSyncIsCloneExample : MonoBehaviour
{
    void Start()
    {
        if (ClonesManager.IsClone()) {
            // Connect to local host
        }
        else {
            // Start local host
        }
    }
}
#endif
```

### ClonesManager.GetArgument()
This will return the custom argument set for the cloned project.  
Check out the [Argument page](https://github.com/314pies/ParrelSync/wiki/Argument) for more details.
