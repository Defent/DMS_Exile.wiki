Author: eraser1


General information:
This function will calculate a position given a center position and an offset and return the value as a 3D position.


## Usage:

		[
			_positionOrObject,
			_relativePosition
		] call DMS_fnc_CalcPos;

<br><br>
## Parameters
* ```_positionOrObject``` < OBJECT > or < ARRAY > (position): The center
<br>
* ```_relativePosition``` < ARRAY > (position): The offset.

<br><br>
## Examples
* Example 1 (from [DMS_fnc_SetRelPositions](https://github.com/Defent/DMS_Exile/blob/master/%40ExileServer/addons/a3_dms/scripts/fn_SetRelPositions.sqf#L34)):<br> ```private _objPos = [_newCPos,_relpos] call DMS_fnc_CalcPos;```


<br><br>
* Example 2 (returns the ATL position 100 meters above "_object"):<br> ```_aboveObject = [_object, [0,0,100]] call DMS_fnc_CalcPos;```