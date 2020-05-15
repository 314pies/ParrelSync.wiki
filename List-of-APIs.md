### ClonesManager.IsClone()
Will return true if this is a cloned project, else false.  
Here's an example usage:  
```
// This should be editor only
#if UNITY_EDITOR
using UnityEngine;
using ParrelSync;

public class ParrelSyncAutoConnent : MonoBehaviour
{
    void Start()
    {
        if (ClonesManager.IsClone()) {
            // Automatically connect to local host
        }
        else {
            // Start local host
        }
    }
}
#endif
```

### ClonesManager.GetArgument()
Will return the custom argument set for the cloned project.  
Check out the [Argument page](https://github.com/314pies/ParrelSync/wiki/Argument) for more details.
