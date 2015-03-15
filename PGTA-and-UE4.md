Not the ideal way to use PGTA in UE4, but it works for now.

Engine/Source/ThirdParty/PGTA/PGTA.build.cs:
```
using UnrealBuildTool;
 
public class PGTA : ModuleRules
{
    public PGTA(TargetInfo Target)
    {
        Type = ModuleType.External;
        
        string PGTAPath = UEBuildConfiguration.UEThirdPartySourceDirectory + "PGTA/PGTA/";
        PublicIncludePaths.Add(PGTAPath + "include");
        PublicLibraryPaths.Add(PGTAPath + "lib");
        
        PublicDelayLoadDLLs.Add("PGTALib.dll");
        PublicAdditionalLibraries.Add("PGTALib.lib");
    }
}

```

Build PGTA in 64 bit, copy these files from the PGTA build/repo:
* Engine/Source/ThirdParty/PGTA/PGTA/include/...
* Engine/Source/ThirdParty/PGTA/PGTA/lib/PGTALib.dll
* Engine/Source/ThirdParty/PGTA/PGTA/lib/PGTALib.lib
* Engine/Source/ThirdParty/PGTA/PGTA/lib/PGTALib.pdb

Create a new c++ project from the UE4 Editor...

In your project directory:
* MyProject/Binaries/Win64/PGTALib.dll
* MyProject/Binaries/Win64/PGTALib.pdb

In your code:
``` #include <akPGTA.h> ```