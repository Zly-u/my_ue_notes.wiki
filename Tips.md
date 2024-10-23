# JsonUtilitiesPlugin is EVIL.
### **It keeps the FouOCKING data as a SHARED POINTER.**

So if you copy the struct - its data pointer will be the same everywhere else.

WHO EVER MADE IT DID NOT UNDERSTOOD THE PRINCIPLE OF BLUEPRINTS WHAT THE FU-..

Sorry, I just wasted too much brain cells trying to debug this thing once at work because noTHiNG MADE ANY UikIG SENSE!!!!!!!!!!

---
# A funny way to mark BP's event as `Authority Only`
![weird_event](https://github.com/Zly-u/my_ue_notes/blob/master/res/BP_authority_only_event.png)

---
# Compile all BPs in the project with a PowerShell script:
> Place into the root directory of the project.
```ps
$current_path = Get-Location
$found_project = ""

Write-Output $current_path

$files = Get-ChildItem $current_path -Filter *.uproject
$files | Foreach-Object {
    $found_project = $_.FullName
    Write-Output $found_project
}

if ($found_project -ne ""){
    Start-Process -NoNewWindow -FilePath "EnginePath\Engine\Binaries\Win64\UE4Editor-Cmd.exe" -ArgumentList "$found_project -run=CompileAllBlueprints -IgnoreFolder=/Game/Developers -log=CompileBlueprint.txt" -Wait
} else {
    Write-Output "no project was found."
}
```

---
# Maintain DDC in the project with a PowerShell script:
> Place into the root directory of the project.
```ps
$current_path = Get-Location
$found_project = ""

Write-Output $current_path

$files = Get-ChildItem $current_path -Filter *.uproject
$files | Foreach-Object {
    $found_project = $_.FullName
    Write-Output $found_project
}

if ($found_project -ne ""){
    Start-Process -NoNewWindow -FilePath "EnginePath\Engine\Binaries\Win64\UE4Editor-Cmd.exe" -ArgumentList "$found_project -run=DerivedDataCache -fill"
} else {
    Write-Output "no project was found."
}
```

---
# When project is sus.
![sus](https://github.com/Zly-u/my_ue_notes/blob/master/res/weird_comment.png)

---

# When WBP make no sense.
* Your references to the UI elements within the WBP you are working with are missing?

### RESTART UE, IT DID SH*T ITSELF!!!

---

# Local Notifications work weirdly on the mobile platforms?
* Well, it's because UE devs are shit at it.
* So you have to finish their implementation.
* Yes, even for iOS, on objective-C

### I hate life.