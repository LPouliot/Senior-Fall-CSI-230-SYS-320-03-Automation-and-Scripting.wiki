# PowerShell Cmdlets and Members

## PowerShell cmdlets

`Cmdlets` are native PowerShell commands, not stand-alone executables. Cmdlets perform an action and typically `return` a Microsoft .NET `object`

PowerShell uses a `Verb-Noun` name pair to name cmdlets.

The `verb` identifies the action that the cmdlet performs, and the noun identifies the resource on which the cmdlet performs its action

```
Get-Help
Get-Process
Get-Service
...
```

### `When to use Dash`

Dash is used for options 
* Ex: -AddressFamily

No dash for command lists (except for the middle) 
* (Ex: Get-NetIPAddress)

## PowerShell cmdlet Properties

Properties are members of the class that contain data. Different types of objects have different properties.

To get the properties of an object, use the `Get-Member cmdlet`.

The `object Proces`s returned from `Get-Process cmdlet` has a property called `ProcessName` which is a `String` type property.

<img width="1032" height="563" alt="image" src="https://github.com/user-attachments/assets/9664c62f-59ef-4a28-a40e-1803642e7245" />

## PowerShell Extended Properties

ScriptProperty: 
* A property defined by script language whose value is the output of a script

AliasProperty: 
* Defines a new name for an existing property

NoteProperty: 
* Defines a property that has a static value

<img width="1627" height="439" alt="image" src="https://github.com/user-attachments/assets/67b82a8e-a4db-4c8a-b4ad-1ee05be4f363" />

## PowerShell Extended Properties

To read more about other types of extended properties:
* https://learn.microsoft.com/en-us/powershell/scripting/developer/cmdlet/extending-properties-for-objects?view=powershell-7.4 


## PowerShell cmdlet Properties

Do not expect the default view of a cmdlet to include every property.

Get-Process displays only 7 properties (and extended properties)

<img width="1258" height="304" alt="image" src="https://github.com/user-attachments/assets/80781630-349a-4852-b077-bad524eec195" />

## PowerShell cmdlet Properties

To see the properties you want, you can use “Select”

<img width="1489" height="504" alt="image" src="https://github.com/user-attachments/assets/9dc95940-d7cd-4b81-8798-3135f68e5d23" />

To all the properties you, you can use “`Select *`”

<img width="1172" height="866" alt="image" src="https://github.com/user-attachments/assets/a369fc27-be9a-447b-be75-f7394dc8301d" />


## PowerShell cmdlet Methods

A "method" is a set of instructions that specify an `action` you can perform on the `object` returned by the `cmdlet`.

`Kill method` for a `Process` Object returned by
`Get-Process` cmdlet, terminates a process.

```
$notepad = Get-Process notepad
$notepad.Kill()
```

<img width="834" height="707" alt="image" src="https://github.com/user-attachments/assets/2b6f0517-1b70-493c-9333-f8a4be02b996" />


## PowerShell Methods

A method belongs an object. Not necessarily returned by a cmdlet. Consider the string object:

<img width="1256" height="157" alt="image" src="https://github.com/user-attachments/assets/05ed227e-3d68-4136-a347-ab874f164ac1" />

The method “Replace” for the string object “This is CSI-230 course” is executed above.

Cmdlets return a list of objects. This list on its own has methods and properties such as Count

<img width="745" height="222" alt="image" src="https://github.com/user-attachments/assets/b9b86ad0-bb74-4836-82dc-30b409b25c92" />


## PowerShell Where-Object

PowerShell includes the `$PSItem` variable and its alias, `$_,` as automatic variables in script blocks that process the current object, such as in the pipeline.

The `$_` automatic variable represents `each object` that's passed to the `Where-Object cmdlet`. The first command uses the script block format, the second command uses the comparison statement format.

<img width="1629" height="264" alt="image" src="https://github.com/user-attachments/assets/4bd50194-ea9c-4237-a44a-f6d8fea367ac" />

<img width="1632" height="714" alt="image" src="https://github.com/user-attachments/assets/a706836b-d21b-4f60-b8cb-45fdaf8f7b21" />

<img width="1629" height="752" alt="image" src="https://github.com/user-attachments/assets/93ed1fe8-21ac-40a9-843d-1c4424142a8c" />

<img width="1620" height="635" alt="image" src="https://github.com/user-attachments/assets/d1254df4-f21c-4f5a-981e-dde01d377cdc" />

## PowerShell Switches (- )

<img width="1613" height="668" alt="image" src="https://github.com/user-attachments/assets/6cefcc57-c985-4e7f-b32a-5c5f1b83c8aa" />

## Help

Help command lets you get information:

`help *service*`

this will give you a list of items on "help" that contains the word "service"

<img width="1235" height="852" alt="image" src="https://github.com/user-attachments/assets/bc262a0a-9a9f-442e-8474-2f49d84fbafc" />

<img width="1538" height="848" alt="image" src="https://github.com/user-attachments/assets/474db4d5-220e-41c5-8502-98206bed4091" />

## Turnication

<img width="1625" height="656" alt="image" src="https://github.com/user-attachments/assets/5dc6d7a9-9887-4ae7-987f-cb93214f8228" />












