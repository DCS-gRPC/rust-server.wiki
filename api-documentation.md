# Protocol Documentation
<a name="top"></a>

## Table of Contents

- [atmosphere.proto](#atmosphere.proto)
    - [GetTemperatureAndPressureRequest](#dcs.GetTemperatureAndPressureRequest)
    - [GetTemperatureAndPressureResponse](#dcs.GetTemperatureAndPressureResponse)
    - [GetWindRequest](#dcs.GetWindRequest)
    - [GetWindResponse](#dcs.GetWindResponse)
    - [GetWindWithTurbulenceRequest](#dcs.GetWindWithTurbulenceRequest)
    - [GetWindWithTurbulenceResponse](#dcs.GetWindWithTurbulenceResponse)
  
- [coalitions.proto](#coalitions.proto)
    - [GetGroupsRequest](#dcs.GetGroupsRequest)
    - [GetGroupsResponse](#dcs.GetGroupsResponse)
    - [GetPlayersRequest](#dcs.GetPlayersRequest)
    - [GetPlayersResponse](#dcs.GetPlayersResponse)
  
- [common.proto](#common.proto)
    - [Airbase](#dcs.Airbase)
    - [Cargo](#dcs.Cargo)
    - [EmptyResponse](#dcs.EmptyResponse)
    - [Group](#dcs.Group)
    - [Initiator](#dcs.Initiator)
    - [MarkPanel](#dcs.MarkPanel)
    - [Position](#dcs.Position)
    - [Scenery](#dcs.Scenery)
    - [Static](#dcs.Static)
    - [Target](#dcs.Target)
    - [Unit](#dcs.Unit)
    - [Unknown](#dcs.Unknown)
    - [Weapon](#dcs.Weapon)
  
    - [AirbaseCategory](#dcs.AirbaseCategory)
    - [Coalition](#dcs.Coalition)
    - [ObjectCategory](#dcs.ObjectCategory)
  
- [controllers.proto](#controllers.proto)
    - [SetAlarmStateRequest](#dcs.SetAlarmStateRequest)
  
    - [SetAlarmStateRequest.AlarmState](#dcs.SetAlarmStateRequest.AlarmState)
  
- [custom.proto](#custom.proto)
    - [EvalRequest](#dcs.EvalRequest)
    - [EvalResponse](#dcs.EvalResponse)
    - [MissionAssignmentRequest](#dcs.MissionAssignmentRequest)
    - [MissionAssignmentResponse](#dcs.MissionAssignmentResponse)
    - [MissionJoinRequest](#dcs.MissionJoinRequest)
    - [MissionJoinResponse](#dcs.MissionJoinResponse)
  
- [dcs.proto](#dcs.proto)
    - [Atmosphere](#dcs.Atmosphere)
    - [Coalitions](#dcs.Coalitions)
    - [Controllers](#dcs.Controllers)
    - [Custom](#dcs.Custom)
    - [Groups](#dcs.Groups)
    - [Hook](#dcs.Hook)
    - [Mission](#dcs.Mission)
    - [Timer](#dcs.Timer)
    - [Triggers](#dcs.Triggers)
    - [Units](#dcs.Units)
    - [World](#dcs.World)
  
- [group.proto](#group.proto)
    - [GetUnitsRequest](#dcs.group.GetUnitsRequest)
    - [GetUnitsResponse](#dcs.group.GetUnitsResponse)
  
    - [GroupCategory](#dcs.group.GroupCategory)
  
- [hook.proto](#hook.proto)
    - [ChatMessage](#dcs.hook.ChatMessage)
    - [GetMissionNameRequest](#dcs.hook.GetMissionNameRequest)
    - [GetMissionNameResponse](#dcs.hook.GetMissionNameResponse)
    - [StreamChatRequest](#dcs.hook.StreamChatRequest)
  
- [mission.proto](#mission.proto)
    - [Event](#dcs.Event)
    - [Event.BaseCaptureEvent](#dcs.Event.BaseCaptureEvent)
    - [Event.BirthEvent](#dcs.Event.BirthEvent)
    - [Event.CrashEvent](#dcs.Event.CrashEvent)
    - [Event.DeadEvent](#dcs.Event.DeadEvent)
    - [Event.DetailedFailureEvent](#dcs.Event.DetailedFailureEvent)
    - [Event.DiscardChairAfterEjectionEvent](#dcs.Event.DiscardChairAfterEjectionEvent)
    - [Event.EjectionEvent](#dcs.Event.EjectionEvent)
    - [Event.EngineShutdownEvent](#dcs.Event.EngineShutdownEvent)
    - [Event.EngineStartupEvent](#dcs.Event.EngineStartupEvent)
    - [Event.HitEvent](#dcs.Event.HitEvent)
    - [Event.HumanFailureEvent](#dcs.Event.HumanFailureEvent)
    - [Event.KillEvent](#dcs.Event.KillEvent)
    - [Event.LandEvent](#dcs.Event.LandEvent)
    - [Event.LandingAfterEjectionEvent](#dcs.Event.LandingAfterEjectionEvent)
    - [Event.LandingQualityMarkEvent](#dcs.Event.LandingQualityMarkEvent)
    - [Event.MarkAddEvent](#dcs.Event.MarkAddEvent)
    - [Event.MarkChangeEvent](#dcs.Event.MarkChangeEvent)
    - [Event.MarkRemoveEvent](#dcs.Event.MarkRemoveEvent)
    - [Event.MissionEndEvent](#dcs.Event.MissionEndEvent)
    - [Event.MissionStartEvent](#dcs.Event.MissionStartEvent)
    - [Event.PilotDeadEvent](#dcs.Event.PilotDeadEvent)
    - [Event.PlayerEnterUnitEvent](#dcs.Event.PlayerEnterUnitEvent)
    - [Event.PlayerLeaveUnitEvent](#dcs.Event.PlayerLeaveUnitEvent)
    - [Event.RefuelingEvent](#dcs.Event.RefuelingEvent)
    - [Event.RefuelingStopEvent](#dcs.Event.RefuelingStopEvent)
    - [Event.ScoreEvent](#dcs.Event.ScoreEvent)
    - [Event.ShootingEndEvent](#dcs.Event.ShootingEndEvent)
    - [Event.ShootingStartEvent](#dcs.Event.ShootingStartEvent)
    - [Event.ShotEvent](#dcs.Event.ShotEvent)
    - [Event.TakeoffEvent](#dcs.Event.TakeoffEvent)
    - [Event.UnitLostEvent](#dcs.Event.UnitLostEvent)
    - [Event.WeaponAddEvent](#dcs.Event.WeaponAddEvent)
    - [StreamEventsRequest](#dcs.StreamEventsRequest)
    - [StreamUnitsRequest](#dcs.StreamUnitsRequest)
    - [UnitUpdate](#dcs.UnitUpdate)
    - [UnitUpdate.UnitGone](#dcs.UnitUpdate.UnitGone)
  
- [timer.proto](#timer.proto)
    - [GetAbsoluteTimeRequest](#dcs.GetAbsoluteTimeRequest)
    - [GetAbsoluteTimeResponse](#dcs.GetAbsoluteTimeResponse)
    - [GetTimeRequest](#dcs.GetTimeRequest)
    - [GetTimeResponse](#dcs.GetTimeResponse)
    - [GetTimeZeroRequest](#dcs.GetTimeZeroRequest)
    - [GetTimeZeroResponse](#dcs.GetTimeZeroResponse)
  
- [trigger.proto](#trigger.proto)
    - [ExplosionRequest](#dcs.ExplosionRequest)
    - [GetUserFlagRequest](#dcs.GetUserFlagRequest)
    - [GetUserFlagResponse](#dcs.GetUserFlagResponse)
    - [IlluminationBombRequest](#dcs.IlluminationBombRequest)
    - [MarkToAllRequest](#dcs.MarkToAllRequest)
    - [MarkToAllResponse](#dcs.MarkToAllResponse)
    - [MarkToCoalitionRequest](#dcs.MarkToCoalitionRequest)
    - [MarkToCoalitionResponse](#dcs.MarkToCoalitionResponse)
    - [MarkToGroupRequest](#dcs.MarkToGroupRequest)
    - [MarkToGroupResponse](#dcs.MarkToGroupResponse)
    - [OutTextForCoalitionRequest](#dcs.OutTextForCoalitionRequest)
    - [OutTextForGroupRequest](#dcs.OutTextForGroupRequest)
    - [OutTextRequest](#dcs.OutTextRequest)
    - [RemoveMarkRequest](#dcs.RemoveMarkRequest)
    - [SetUserFlagRequest](#dcs.SetUserFlagRequest)
    - [SignalFlareRequest](#dcs.SignalFlareRequest)
    - [SmokeRequest](#dcs.SmokeRequest)
  
    - [SignalFlareRequest.FlareColor](#dcs.SignalFlareRequest.FlareColor)
    - [SmokeRequest.SmokeColor](#dcs.SmokeRequest.SmokeColor)
  
- [unit.proto](#unit.proto)
    - [GetRadarRequest](#dcs.GetRadarRequest)
    - [GetRadarResponse](#dcs.GetRadarResponse)
    - [GetUnitDescriptorRequest](#dcs.GetUnitDescriptorRequest)
    - [GetUnitDescriptorResponse](#dcs.GetUnitDescriptorResponse)
    - [GetUnitPlayerNameRequest](#dcs.GetUnitPlayerNameRequest)
    - [GetUnitPlayerNameResponse](#dcs.GetUnitPlayerNameResponse)
    - [GetUnitPositionRequest](#dcs.GetUnitPositionRequest)
    - [GetUnitPositionResponse](#dcs.GetUnitPositionResponse)
  
- [world.proto](#world.proto)
    - [GetAirbasesRequest](#dcs.GetAirbasesRequest)
    - [GetAirbasesResponse](#dcs.GetAirbasesResponse)
    - [GetMarkPanelsRequest](#dcs.GetMarkPanelsRequest)
    - [GetMarkPanelsResponse](#dcs.GetMarkPanelsResponse)
  
- [Scalar Value Types](#scalar-value-types)



<a name="atmosphere.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## atmosphere.proto



<a name="dcs.GetTemperatureAndPressureRequest"></a>

### GetTemperatureAndPressureRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| position | [Position](#dcs.Position) |  | The position on the map we want the wind information for. Requires lat/lon/alt fields to be populated, there are no default values |






<a name="dcs.GetTemperatureAndPressureResponse"></a>

### GetTemperatureAndPressureResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| temperature | [float](#float) |  | The temperature in Kelvin |
| pressure | [float](#float) |  | The pressure in Pascals |






<a name="dcs.GetWindRequest"></a>

### GetWindRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| position | [Position](#dcs.Position) |  | The position on the map we want the wind information for. Requires lat/lon/alt fields to be populated, there are no default values |






<a name="dcs.GetWindResponse"></a>

### GetWindResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| heading | [float](#float) |  | The heading the wind is coming from. |
| strength | [float](#float) |  | The strength of the wind in meters per second |






<a name="dcs.GetWindWithTurbulenceRequest"></a>

### GetWindWithTurbulenceRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| position | [Position](#dcs.Position) |  | The position on the map we want the wind information for. Requires lat/lon/alt fields to be populated, there are no default values |






<a name="dcs.GetWindWithTurbulenceResponse"></a>

### GetWindWithTurbulenceResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| heading | [float](#float) |  | The heading the wind is coming from. |
| strength | [float](#float) |  | The strength of the wind in meters per second |





 

 

 

 



<a name="coalitions.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## coalitions.proto



<a name="dcs.GetGroupsRequest"></a>

### GetGroupsRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| coalition | [Coalition](#dcs.Coalition) |  |  |
| category | [group.GroupCategory](#dcs.group.GroupCategory) | optional |  |






<a name="dcs.GetGroupsResponse"></a>

### GetGroupsResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| groups | [Group](#dcs.Group) | repeated |  |






<a name="dcs.GetPlayersRequest"></a>

### GetPlayersRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| coalition | [Coalition](#dcs.Coalition) |  |  |






<a name="dcs.GetPlayersResponse"></a>

### GetPlayersResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| units | [Unit](#dcs.Unit) | repeated |  |





 

 

 

 



<a name="common.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## common.proto



<a name="dcs.Airbase"></a>

### Airbase
An instance of a DCS Airfield


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [uint32](#uint32) | optional | The DCS generated ID. Only used when the airfield is also a unit (e.g. an Aicraft Carrier) |
| name | [string](#string) |  | TODO: Fill this in |
| callsign | [string](#string) |  | TODO: Fill this in |
| coalition | [Coalition](#dcs.Coalition) |  | The coalition the unit belongs to. This can change mid-mission if an airfield is captured |
| position | [Position](#dcs.Position) |  | The position of the center point of the airfield. |
| category | [AirbaseCategory](#dcs.AirbaseCategory) |  | What category the airfield belongs to. |
| display_name | [string](#string) |  | TODO: Fill this in |






<a name="dcs.Cargo"></a>

### Cargo







<a name="dcs.EmptyResponse"></a>

### EmptyResponse
A generic empty response

A generic empty response used in APIs that do not return any values to the client






<a name="dcs.Group"></a>

### Group
An instance of a DCS group


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [uint32](#uint32) |  | The DCS generated ID |
| name | [string](#string) |  | The name of the group as assigned in the mission editor |






<a name="dcs.Initiator"></a>

### Initiator



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| unknown | [Unknown](#dcs.Unknown) |  |  |
| unit | [Unit](#dcs.Unit) |  |  |
| weapon | [Weapon](#dcs.Weapon) |  |  |
| static | [Static](#dcs.Static) |  |  |
| scenery | [Scenery](#dcs.Scenery) |  |  |
| airbase | [Airbase](#dcs.Airbase) |  |  |
| cargo | [Cargo](#dcs.Cargo) |  |  |






<a name="dcs.MarkPanel"></a>

### MarkPanel



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [uint32](#uint32) |  |  |
| time | [double](#double) |  | I have no idea what this time value means |
| initiator | [Unit](#dcs.Unit) |  |  |
| coalition | [Coalition](#dcs.Coalition) | optional |  |
| group_id | [uint32](#uint32) | optional |  |
| text | [string](#string) | optional |  |
| position | [Position](#dcs.Position) |  |  |






<a name="dcs.Position"></a>

### Position
Position of an object in DCS

Latitude and Longitude are in Decimal Degrees format (e.g. 41.33 / 37.21). Negative values are used for West of the
meridian and south of the equator

Altitude is given in meters above Mean Sea Level (MSL) and can be a decimal value.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| lat | [double](#double) |  | Latitude in Decimal Degrees format |
| lon | [double](#double) |  | Longitude in Decimal Degrees format |
| alt | [double](#double) |  | Altitude in Meters above Mean Sea Level (MSL) |






<a name="dcs.Scenery"></a>

### Scenery







<a name="dcs.Static"></a>

### Static







<a name="dcs.Target"></a>

### Target



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| unknown | [Unknown](#dcs.Unknown) |  |  |
| unit | [Unit](#dcs.Unit) |  |  |
| weapon | [Weapon](#dcs.Weapon) |  |  |
| static | [Static](#dcs.Static) |  |  |
| scenery | [Scenery](#dcs.Scenery) |  |  |
| airbase | [Airbase](#dcs.Airbase) |  |  |
| cargo | [Cargo](#dcs.Cargo) |  |  |






<a name="dcs.Unit"></a>

### Unit
An instance of a DCS Unit

A unit is an &#34;active&#34; unit in a DCS mission. This means it has an attached AI that moves and shoots. Units include
aircraft, ground units, ships, weapons etc.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [uint32](#uint32) |  | The DCS generated ID |
| name | [string](#string) |  | The name of the unit as assigned in the mission editor |
| callsign | [string](#string) |  | The DCS assigned callsign if one exists. e.g. &#34;Enfield 11&#34; |
| coalition | [Coalition](#dcs.Coalition) |  | The coalition the unit belongs to |
| type | [string](#string) |  | The DCS type-name of the unit. e.g &#34;MiG-29A&#34;, &#34;ZSU_57_2&#34; or &#34;Hawk ln&#34; |
| position | [Position](#dcs.Position) |  | The position of the unit |
| player_name | [string](#string) | optional | The name of the player if one is in control of the unit |
| group_name | [string](#string) |  | The name of the group that the unit belongs to |
| number_in_group | [uint32](#uint32) |  | The number of this unit in the group. Does not change as units are destroyed |
| speed | [double](#double) |  | The horizontal speed of the unit. If it is doing mach one straight up then the speed will be 0 |
| heading | [double](#double) |  | The heading of the unit |






<a name="dcs.Unknown"></a>

### Unknown
This type is returned if an object category cannot be determined

The base object includes the `getName()` function so even for an unknown type we _should_ be able to get the name


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |






<a name="dcs.Weapon"></a>

### Weapon
An instance of a DCS weapon

These weapons include everything from autocannon HE shells up to massive ship-killer missiles


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [uint32](#uint32) |  | The DCS generated ID |
| type | [string](#string) |  | The DCS type-name of the weapon. e.g &#34;Matra_S530D&#34;, &#34;HAWK_RAKETA&#34; or &#34;weapons.shells.53-UOR-281U&#34; |
| position | [Position](#dcs.Position) |  | The position of the Weapon |





 


<a name="dcs.AirbaseCategory"></a>

### AirbaseCategory
The category the object belongs to

Some of these are less than obvious. For example an oilrig counts as a HELIPAD airfield.

| Name | Number | Description |
| ---- | ------ | ----------- |
| AIRDROME | 0 |  |
| HELIPAD | 1 |  |
| SHIP | 2 |  |



<a name="dcs.Coalition"></a>

### Coalition
Coalitions in DCS

The coalitions supported by DCS. The NEUTRAL coalition is a relatively new one and may not be as supported as 
the belligerant ones.

| Name | Number | Description |
| ---- | ------ | ----------- |
| NEUTRAL | 0 |  |
| RED | 1 |  |
| BLUE | 2 |  |



<a name="dcs.ObjectCategory"></a>

### ObjectCategory
The category the object belongs to

All DCS objects are one of the following categories. DCS itself does not use the UNKNOWN enum value but we use it
in GRPC as a fallback in case of issues determining the category.

See https://wiki.hoggitworld.com/view/DCS_Class_Object for more information

| Name | Number | Description |
| ---- | ------ | ----------- |
| UNKNOWN | 0 |  |
| UNIT | 1 |  |
| WEAPON | 2 |  |
| STATIC | 3 |  |
| SCENERY | 4 |  |
| BASE | 5 |  |
| CARGO | 6 |  |


 

 

 



<a name="controllers.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## controllers.proto



<a name="dcs.SetAlarmStateRequest"></a>

### SetAlarmStateRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| group_name | [string](#string) |  |  |
| unit_name | [string](#string) |  |  |
| alarm_state | [SetAlarmStateRequest.AlarmState](#dcs.SetAlarmStateRequest.AlarmState) |  |  |





 


<a name="dcs.SetAlarmStateRequest.AlarmState"></a>

### SetAlarmStateRequest.AlarmState


| Name | Number | Description |
| ---- | ------ | ----------- |
| AUTO | 0 |  |
| GREEN | 1 |  |
| RED | 2 |  |


 

 

 



<a name="custom.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## custom.proto



<a name="dcs.EvalRequest"></a>

### EvalRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| lua | [string](#string) |  |  |






<a name="dcs.EvalResponse"></a>

### EvalResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| json | [string](#string) |  |  |






<a name="dcs.MissionAssignmentRequest"></a>

### MissionAssignmentRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| unit_name | [string](#string) |  |  |
| mission_type | [string](#string) |  |  |






<a name="dcs.MissionAssignmentResponse"></a>

### MissionAssignmentResponse







<a name="dcs.MissionJoinRequest"></a>

### MissionJoinRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| unit_name | [string](#string) |  |  |
| mission_code | [int32](#int32) |  |  |






<a name="dcs.MissionJoinResponse"></a>

### MissionJoinResponse






 

 

 

 



<a name="dcs.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## dcs.proto


 

 

 


<a name="dcs.Atmosphere"></a>

### Atmosphere
https://wiki.hoggitworld.com/view/DCS_singleton_atmosphere

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetWind | [GetWindRequest](#dcs.GetWindRequest) | [GetWindResponse](#dcs.GetWindResponse) | https://wiki.hoggitworld.com/view/DCS_func_getWind |
| GetWindWithTurbulence | [GetWindWithTurbulenceRequest](#dcs.GetWindWithTurbulenceRequest) | [GetWindWithTurbulenceResponse](#dcs.GetWindWithTurbulenceResponse) | https://wiki.hoggitworld.com/view/DCS_func_getWindWithTurbulence |
| GetTemperatureAndPressure | [GetTemperatureAndPressureRequest](#dcs.GetTemperatureAndPressureRequest) | [GetTemperatureAndPressureResponse](#dcs.GetTemperatureAndPressureResponse) | https://wiki.hoggitworld.com/view/DCS_func_getWindWithTurbulence |


<a name="dcs.Coalitions"></a>

### Coalitions
https://wiki.hoggitworld.com/view/DCS_singleton_coalition

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetPlayers | [GetPlayersRequest](#dcs.GetPlayersRequest) | [GetPlayersResponse](#dcs.GetPlayersResponse) | https://wiki.hoggitworld.com/view/DCS_func_getPlayers |
| GetGroups | [GetGroupsRequest](#dcs.GetGroupsRequest) | [GetGroupsResponse](#dcs.GetGroupsResponse) | https://wiki.hoggitworld.com/view/DCS_func_getGroups |


<a name="dcs.Controllers"></a>

### Controllers


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| SetAlarmState | [SetAlarmStateRequest](#dcs.SetAlarmStateRequest) | [EmptyResponse](#dcs.EmptyResponse) | https://wiki.hoggitworld.com/view/DCS_option_alarmState |


<a name="dcs.Custom"></a>

### Custom
The Custom service is for APIs that do not map to the &#34;standard library&#34; of DCS APIs provided
by Eagle Dynamics.

Expect to find APIs here that may be useful for mission frameworks etc.

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| RequestMissionAssignment | [MissionAssignmentRequest](#dcs.MissionAssignmentRequest) | [MissionAssignmentResponse](#dcs.MissionAssignmentResponse) | DCT Function |
| JoinMission | [MissionJoinRequest](#dcs.MissionJoinRequest) | [MissionJoinResponse](#dcs.MissionJoinResponse) | DCT Function |
| Eval | [EvalRequest](#dcs.EvalRequest) | [EvalResponse](#dcs.EvalResponse) | Evaluate some Lua inside of the mission and return the result as a JSON string. Disabled by default. |


<a name="dcs.Groups"></a>

### Groups
https://wiki.hoggitworld.com/view/DCS_Class_Group

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetUnits | [group.GetUnitsRequest](#dcs.group.GetUnitsRequest) | [group.GetUnitsResponse](#dcs.group.GetUnitsResponse) | https://wiki.hoggitworld.com/view/DCS_func_getUnits |


<a name="dcs.Hook"></a>

### Hook
APis that are part of the hook environment

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetMissionName | [hook.GetMissionNameRequest](#dcs.hook.GetMissionNameRequest) | [hook.GetMissionNameResponse](#dcs.hook.GetMissionNameResponse) | https://wiki.hoggitworld.com/view/DCS_func_getMissionName |
| StreamChat | [hook.StreamChatRequest](#dcs.hook.StreamChatRequest) | [hook.ChatMessage](#dcs.hook.ChatMessage) stream | Stream all chat messages. |


<a name="dcs.Mission"></a>

### Mission
Contains the streaming APIs that streaming information out of the DCS server.

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| StreamEvents | [StreamEventsRequest](#dcs.StreamEventsRequest) | [Event](#dcs.Event) stream | Streams DCS game generated Events. See https://wiki.hoggitworld.com/view/Category:Events |
| StreamUnits | [StreamUnitsRequest](#dcs.StreamUnitsRequest) | [UnitUpdate](#dcs.UnitUpdate) stream | Streams unit updates Provides similar functionality as Tacview but at a much lower update rate so puts less load on the server. Suitable for things like online maps but not as a Tacview replacement. |


<a name="dcs.Timer"></a>

### Timer
https://wiki.hoggitworld.com/view/DCS_singleton_timer

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetTime | [GetTimeRequest](#dcs.GetTimeRequest) | [GetTimeResponse](#dcs.GetTimeResponse) | https://wiki.hoggitworld.com/view/DCS_func_getTime |
| GetAbsoluteTime | [GetAbsoluteTimeRequest](#dcs.GetAbsoluteTimeRequest) | [GetAbsoluteTimeResponse](#dcs.GetAbsoluteTimeResponse) | https://wiki.hoggitworld.com/view/DCS_func_getAbsTime |
| GetTimeZero | [GetTimeZeroRequest](#dcs.GetTimeZeroRequest) | [GetTimeZeroResponse](#dcs.GetTimeZeroResponse) | https://wiki.hoggitworld.com/view/DCS_func_getTime0 |


<a name="dcs.Triggers"></a>

### Triggers
https://wiki.hoggitworld.com/view/DCS_singleton_trigger

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| OutText | [OutTextRequest](#dcs.OutTextRequest) | [EmptyResponse](#dcs.EmptyResponse) | https://wiki.hoggitworld.com/view/DCS_func_outText |
| OutTextForCoalition | [OutTextForCoalitionRequest](#dcs.OutTextForCoalitionRequest) | [EmptyResponse](#dcs.EmptyResponse) | https://wiki.hoggitworld.com/view/DCS_func_outTextForCoalition |
| OutTextForGroup | [OutTextForGroupRequest](#dcs.OutTextForGroupRequest) | [EmptyResponse](#dcs.EmptyResponse) | https://wiki.hoggitworld.com/view/DCS_func_outTextForGroup |
| GetUserFlag | [GetUserFlagRequest](#dcs.GetUserFlagRequest) | [GetUserFlagResponse](#dcs.GetUserFlagResponse) | https://wiki.hoggitworld.com/view/DCS_func_getUserFlag |
| SetUserFlag | [SetUserFlagRequest](#dcs.SetUserFlagRequest) | [EmptyResponse](#dcs.EmptyResponse) | https://wiki.hoggitworld.com/view/DCS_func_setUserFlag |
| MarkToAll | [MarkToAllRequest](#dcs.MarkToAllRequest) | [MarkToAllResponse](#dcs.MarkToAllResponse) | https://wiki.hoggitworld.com/view/DCS_func_markToAll |
| MarkToCoalition | [MarkToCoalitionRequest](#dcs.MarkToCoalitionRequest) | [MarkToCoalitionResponse](#dcs.MarkToCoalitionResponse) | https://wiki.hoggitworld.com/view/DCS_func_markToCoalition |
| MarkToGroup | [MarkToGroupRequest](#dcs.MarkToGroupRequest) | [MarkToGroupResponse](#dcs.MarkToGroupResponse) | https://wiki.hoggitworld.com/view/DCS_func_markToGroup |
| RemoveMark | [RemoveMarkRequest](#dcs.RemoveMarkRequest) | [EmptyResponse](#dcs.EmptyResponse) | https://wiki.hoggitworld.com/view/DCS_func_removeMark |
| Explosion | [ExplosionRequest](#dcs.ExplosionRequest) | [EmptyResponse](#dcs.EmptyResponse) | https://wiki.hoggitworld.com/view/DCS_func_explosion |
| Smoke | [SmokeRequest](#dcs.SmokeRequest) | [EmptyResponse](#dcs.EmptyResponse) | https://wiki.hoggitworld.com/view/DCS_func_smoke |
| IlluminationBomb | [IlluminationBombRequest](#dcs.IlluminationBombRequest) | [EmptyResponse](#dcs.EmptyResponse) | https://wiki.hoggitworld.com/view/DCS_func_illuminationBomb |
| SignalFlare | [SignalFlareRequest](#dcs.SignalFlareRequest) | [EmptyResponse](#dcs.EmptyResponse) | https://wiki.hoggitworld.com/view/DCS_func_signalFlare |


<a name="dcs.Units"></a>

### Units
https://wiki.hoggitworld.com/view/DCS_Class_Unit

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetRadar | [GetRadarRequest](#dcs.GetRadarRequest) | [GetRadarResponse](#dcs.GetRadarResponse) | https://wiki.hoggitworld.com/view/DCS_func_getRadar |
| GetPosition | [GetUnitPositionRequest](#dcs.GetUnitPositionRequest) | [GetUnitPositionResponse](#dcs.GetUnitPositionResponse) | https://wiki.hoggitworld.com/view/DCS_func_getPoint |
| GetPlayerName | [GetUnitPlayerNameRequest](#dcs.GetUnitPlayerNameRequest) | [GetUnitPlayerNameResponse](#dcs.GetUnitPlayerNameResponse) | https://wiki.hoggitworld.com/view/DCS_func_getPlayerName |
| GetUnitDescriptor | [GetUnitDescriptorRequest](#dcs.GetUnitDescriptorRequest) | [GetUnitDescriptorResponse](#dcs.GetUnitDescriptorResponse) |  |


<a name="dcs.World"></a>

### World
https://wiki.hoggitworld.com/view/DCS_singleton_world

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetAirbases | [GetAirbasesRequest](#dcs.GetAirbasesRequest) | [GetAirbasesResponse](#dcs.GetAirbasesResponse) | https://wiki.hoggitworld.com/view/DCS_func_getAirbases |
| GetMarkPanels | [GetMarkPanelsRequest](#dcs.GetMarkPanelsRequest) | [GetMarkPanelsResponse](#dcs.GetMarkPanelsResponse) | https://wiki.hoggitworld.com/view/DCS_func_getMarkPanels |

 



<a name="group.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## group.proto



<a name="dcs.group.GetUnitsRequest"></a>

### GetUnitsRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| group_name | [string](#string) |  |  |
| active | [bool](#bool) | optional | Whether the response should include only active units (`true`), only inactive units (`false`), or all units (`nil`). |






<a name="dcs.group.GetUnitsResponse"></a>

### GetUnitsResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| units | [dcs.Unit](#dcs.Unit) | repeated |  |





 


<a name="dcs.group.GroupCategory"></a>

### GroupCategory


| Name | Number | Description |
| ---- | ------ | ----------- |
| AIRPLANE | 0 |  |
| HELICOPTER | 1 |  |
| GROUND | 2 |  |
| SHIP | 3 |  |
| TRAIN | 4 |  |


 

 

 



<a name="hook.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## hook.proto



<a name="dcs.hook.ChatMessage"></a>

### ChatMessage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| player_id | [uint32](#uint32) |  | The ID of the player sending the chat messaage. |
| message | [string](#string) |  | The chat message. |
| all | [bool](#bool) |  | Whether the message was send to all or only to allies. |






<a name="dcs.hook.GetMissionNameRequest"></a>

### GetMissionNameRequest







<a name="dcs.hook.GetMissionNameResponse"></a>

### GetMissionNameResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |






<a name="dcs.hook.StreamChatRequest"></a>

### StreamChatRequest






 

 

 

 



<a name="mission.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## mission.proto



<a name="dcs.Event"></a>

### Event
The DCS Event information. Contains event information and a timestamp.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| time | [double](#double) |  | The event&#39;s mission time. |
| shot | [Event.ShotEvent](#dcs.Event.ShotEvent) |  |  |
| hit | [Event.HitEvent](#dcs.Event.HitEvent) |  |  |
| takeoff | [Event.TakeoffEvent](#dcs.Event.TakeoffEvent) |  |  |
| land | [Event.LandEvent](#dcs.Event.LandEvent) |  |  |
| crash | [Event.CrashEvent](#dcs.Event.CrashEvent) |  |  |
| ejection | [Event.EjectionEvent](#dcs.Event.EjectionEvent) |  |  |
| refueling | [Event.RefuelingEvent](#dcs.Event.RefuelingEvent) |  |  |
| dead | [Event.DeadEvent](#dcs.Event.DeadEvent) |  |  |
| pilot_dead | [Event.PilotDeadEvent](#dcs.Event.PilotDeadEvent) |  |  |
| base_capture | [Event.BaseCaptureEvent](#dcs.Event.BaseCaptureEvent) |  |  |
| mission_start | [Event.MissionStartEvent](#dcs.Event.MissionStartEvent) |  |  |
| mission_end | [Event.MissionEndEvent](#dcs.Event.MissionEndEvent) |  |  |
| refueling_stop | [Event.RefuelingStopEvent](#dcs.Event.RefuelingStopEvent) |  |  |
| birth | [Event.BirthEvent](#dcs.Event.BirthEvent) |  |  |
| human_failure | [Event.HumanFailureEvent](#dcs.Event.HumanFailureEvent) |  |  |
| detailedFailure | [Event.DetailedFailureEvent](#dcs.Event.DetailedFailureEvent) |  |  |
| engine_startup | [Event.EngineStartupEvent](#dcs.Event.EngineStartupEvent) |  |  |
| engine_shutdown | [Event.EngineShutdownEvent](#dcs.Event.EngineShutdownEvent) |  |  |
| player_enter_unit | [Event.PlayerEnterUnitEvent](#dcs.Event.PlayerEnterUnitEvent) |  |  |
| player_leave_unit | [Event.PlayerLeaveUnitEvent](#dcs.Event.PlayerLeaveUnitEvent) |  |  |
| shooting_start | [Event.ShootingStartEvent](#dcs.Event.ShootingStartEvent) |  |  |
| shooting_end | [Event.ShootingEndEvent](#dcs.Event.ShootingEndEvent) |  |  |
| mark_add | [Event.MarkAddEvent](#dcs.Event.MarkAddEvent) |  |  |
| mark_change | [Event.MarkChangeEvent](#dcs.Event.MarkChangeEvent) |  |  |
| mark_remove | [Event.MarkRemoveEvent](#dcs.Event.MarkRemoveEvent) |  |  |
| kill | [Event.KillEvent](#dcs.Event.KillEvent) |  |  |
| score | [Event.ScoreEvent](#dcs.Event.ScoreEvent) |  |  |
| unit_lost | [Event.UnitLostEvent](#dcs.Event.UnitLostEvent) |  |  |
| landingAfterEjection | [Event.LandingAfterEjectionEvent](#dcs.Event.LandingAfterEjectionEvent) |  |  |
| discardChairAfterEjection | [Event.DiscardChairAfterEjectionEvent](#dcs.Event.DiscardChairAfterEjectionEvent) |  |  |
| weapon_add | [Event.WeaponAddEvent](#dcs.Event.WeaponAddEvent) |  |  |
| landing_quality_mark | [Event.LandingQualityMarkEvent](#dcs.Event.LandingQualityMarkEvent) |  |  |






<a name="dcs.Event.BaseCaptureEvent"></a>

### Event.BaseCaptureEvent
Occurs when a ground unit captures either an airbase or a farp.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that captured the base. |
| place | [Airbase](#dcs.Airbase) |  | The airbase that was captured, can be a FARP or Airbase |






<a name="dcs.Event.BirthEvent"></a>

### Event.BirthEvent
Occurs when any object is spawned into the mission.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that was spawned. |
| place | [Airbase](#dcs.Airbase) | optional | The airbase, farp or ship the unit took off from. |






<a name="dcs.Event.CrashEvent"></a>

### Event.CrashEvent
Occurs when an aircraft crashes into the ground and is completely
destroyed.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that crashed. |






<a name="dcs.Event.DeadEvent"></a>

### Event.DeadEvent
Occurs when an object is completely destroyed.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that has been destroyed. |






<a name="dcs.Event.DetailedFailureEvent"></a>

### Event.DetailedFailureEvent
Occurs when a system on an aircraft fails. This can be due to damage or due to random failures
set up in the mission editor.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| target | [Target](#dcs.Target) |  | The target the failure occurred for. |






<a name="dcs.Event.DiscardChairAfterEjectionEvent"></a>

### Event.DiscardChairAfterEjectionEvent
A pilot detached from their ejection seat.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The ejection seat. |
| target | [Target](#dcs.Target) |  | The pilot. |






<a name="dcs.Event.EjectionEvent"></a>

### Event.EjectionEvent
Occurs when a pilot ejects from its aircraft.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The unit a pilot ejected from. |
| target | [Target](#dcs.Target) |  | The ejection seat. |






<a name="dcs.Event.EngineShutdownEvent"></a>

### Event.EngineShutdownEvent



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | Occurs when any aircraft shuts down its engines. |
| place | [Airbase](#dcs.Airbase) |  | The airbase, farp or ship the unit shut down their engine at. |






<a name="dcs.Event.EngineStartupEvent"></a>

### Event.EngineStartupEvent
Occurs when any aircraft starts its engines.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that starts its engines. |
| place | [Airbase](#dcs.Airbase) |  | The airbase, farp or ship the unit started their engine at. |






<a name="dcs.Event.HitEvent"></a>

### Event.HitEvent
Occurs when an object is hit by a weapon.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) | optional | The object that fired the weapon. Not set when for example fyling an aircraft into a building (building will be the target and weapon_name the name of the aircraft). |
| weapon | [Weapon](#dcs.Weapon) |  | The weapon that the target has been hit with. |
| target | [Target](#dcs.Target) |  | The object that has been hit. |
| weapon_name | [string](#string) |  | The weapon the target got hit by. |






<a name="dcs.Event.HumanFailureEvent"></a>

### Event.HumanFailureEvent
Occurs e.g. when a player controlled aircraft blacks out.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The unit the system failure occurred in. |






<a name="dcs.Event.KillEvent"></a>

### Event.KillEvent
Occurs when an object is killed by a weapon.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that fired the weapon. |
| weapon | [Weapon](#dcs.Weapon) |  | The weapon that the target has been killed with. |
| target | [Target](#dcs.Target) |  | The object that has been killed. |
| weapon_name | [string](#string) |  | The name of the weapon that killed the target (exists instead of weapon for weapons that trigger the shooting start and end events). |






<a name="dcs.Event.LandEvent"></a>

### Event.LandEvent
Occurs when an aircraft lands at an airbase, farp or ship.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that landed. |
| place | [Airbase](#dcs.Airbase) |  | The airbase, farp or ship the unit landed at. |






<a name="dcs.Event.LandingAfterEjectionEvent"></a>

### Event.LandingAfterEjectionEvent
A pilot detached from their ejection seat.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The ejected pilot. |
| place | [Position](#dcs.Position) |  | The position the pilot landed at. |






<a name="dcs.Event.LandingQualityMarkEvent"></a>

### Event.LandingQualityMarkEvent
Occurs when an aircraft receives an LSO rating after recovering on an aircraft carrier.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The aircraft that received the rating. |
| comment | [string](#string) |  | The rating. |






<a name="dcs.Event.MarkAddEvent"></a>

### Event.MarkAddEvent
Occurs when marks get added to the mission by players or scripting
functions.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that added the mark. |
| group_id | [uint64](#uint64) |  | The group the mark&#39;s visibility is restricted for. |
| coalition | [Coalition](#dcs.Coalition) |  | The coalition the mark&#39;s visibility is restricted for. |
| id | [uint32](#uint32) |  | The mark&#39;s id. |
| pos | [Position](#dcs.Position) |  | The position the mark has been added at. |
| text | [string](#string) |  | The mark&#39;s label. |






<a name="dcs.Event.MarkChangeEvent"></a>

### Event.MarkChangeEvent
Occurs when marks got changed.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that changed the mark. |
| group_id | [uint64](#uint64) |  | The group the mark&#39;s visibility is restricted for. |
| coalition | [Coalition](#dcs.Coalition) |  | The coalition the mark&#39;s visibility is restricted for. |
| id | [uint32](#uint32) |  | The mark&#39;s id. |
| pos | [Position](#dcs.Position) |  | The position of the changed mark. |
| text | [string](#string) |  | The mark&#39;s label. |






<a name="dcs.Event.MarkRemoveEvent"></a>

### Event.MarkRemoveEvent
Occurs when marks get removed.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that removed the mark. |
| group_id | [uint64](#uint64) |  | The group the mark&#39;s visibility is restricted for. |
| coalition | [Coalition](#dcs.Coalition) |  | The coalition the mark&#39;s visibility is restricted for. |
| id | [uint32](#uint32) |  | The mark&#39;s id. |
| pos | [Position](#dcs.Position) |  | The position the mark has been removed from. |
| text | [string](#string) |  | The mark&#39;s label. |






<a name="dcs.Event.MissionEndEvent"></a>

### Event.MissionEndEvent
Occurs when the mission stops.






<a name="dcs.Event.MissionStartEvent"></a>

### Event.MissionStartEvent
Occurs when the mission starts.






<a name="dcs.Event.PilotDeadEvent"></a>

### Event.PilotDeadEvent
Occurs when a pilot of an aircraft is killed. Can occur either if the
player is alive and crashes (in this case both this and the [CrashEvent]
event will be fired) or if a weapon kills the pilot without completely
destroying the plane.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The unit the pilot has died in. |






<a name="dcs.Event.PlayerEnterUnitEvent"></a>

### Event.PlayerEnterUnitEvent
Occurs when a player takes direct control of a unit.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The unit the player took control of. |






<a name="dcs.Event.PlayerLeaveUnitEvent"></a>

### Event.PlayerLeaveUnitEvent
Occurs when a player relieves direct control of a unit.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The unit the player relieves control of. |






<a name="dcs.Event.RefuelingEvent"></a>

### Event.RefuelingEvent
Occurs when an aircraft connects with a tanker and begins taking on fuel.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that is receiving fuel. |






<a name="dcs.Event.RefuelingStopEvent"></a>

### Event.RefuelingStopEvent
Occurs when an aircraft is finished taking fuel.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | he unit that was receiving fuel. |






<a name="dcs.Event.ScoreEvent"></a>

### Event.ScoreEvent
A score change (doesn&#39;t contain any useful information)






<a name="dcs.Event.ShootingEndEvent"></a>

### Event.ShootingEndEvent
Occurs when a unit stops firing a machine gun- or autocannon-based weapon.
Event will always correspond with a [ShootingStartEvent] event.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that was shooting and has no stopped firing. |
| weapon_name | [string](#string) |  | The name of the shoot weapon. |






<a name="dcs.Event.ShootingStartEvent"></a>

### Event.ShootingStartEvent
Occurs when a unit begins firing a machine gun- or autocannon-based weapon
(weapons with a high rate of fire). Other weapons are handled by
[ShotEvent].


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that started firing. |
| weapon_name | [string](#string) |  | The name of the shoot weapon. |






<a name="dcs.Event.ShotEvent"></a>

### Event.ShotEvent
Occurs when a unit fires a weapon (but no machine gun- or autocannon-based
weapons - those are handled by [ShootingStartEvent]).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that fired the weapon. |
| weapon | [Weapon](#dcs.Weapon) |  | The weapon that has been fired. |






<a name="dcs.Event.TakeoffEvent"></a>

### Event.TakeoffEvent
Occurs when an aircraft takes off from an airbase, farp, or ship.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that took off. |
| place | [Airbase](#dcs.Airbase) |  | The airbase, farp or ship the unit took off from. |






<a name="dcs.Event.UnitLostEvent"></a>

### Event.UnitLostEvent
A unit got destroyed.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that got destroyed weapon. |






<a name="dcs.Event.WeaponAddEvent"></a>

### Event.WeaponAddEvent
Fired for each payload of an aircraft spawened midair.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| initiator | [Initiator](#dcs.Initiator) |  | The object that got spawned. |
| weapon_name | [string](#string) |  | The name of the payload. |






<a name="dcs.StreamEventsRequest"></a>

### StreamEventsRequest







<a name="dcs.StreamUnitsRequest"></a>

### StreamUnitsRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| poll_rate | [uint32](#uint32) | optional | The poll rate in seconds at which the gRPC server communicates with the DCS mission to retrieve the latest unit positions. The lower the `poll_rate` the higher the amount of requests send to to the DCS mission. Default: 5 |
| max_backoff | [uint32](#uint32) | optional | The maximum backoff in seconds which the gRPC postpones polling units that haven&#39;t moved recently. This is an optimization to dynamically reduce the poll rate for stationary units. Set it to the same value as `poll_rate` to disable the backoff. Default: 30 |






<a name="dcs.UnitUpdate"></a>

### UnitUpdate



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| unit | [Unit](#dcs.Unit) |  | The unit is either new or its position changed. |
| gone | [UnitUpdate.UnitGone](#dcs.UnitUpdate.UnitGone) |  | The unit does not exist anymore. |






<a name="dcs.UnitUpdate.UnitGone"></a>

### UnitUpdate.UnitGone



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [uint32](#uint32) |  |  |
| name | [string](#string) |  |  |





 

 

 

 



<a name="timer.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## timer.proto



<a name="dcs.GetAbsoluteTimeRequest"></a>

### GetAbsoluteTimeRequest







<a name="dcs.GetAbsoluteTimeResponse"></a>

### GetAbsoluteTimeResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| time | [double](#double) |  |  |






<a name="dcs.GetTimeRequest"></a>

### GetTimeRequest







<a name="dcs.GetTimeResponse"></a>

### GetTimeResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| time | [double](#double) |  |  |






<a name="dcs.GetTimeZeroRequest"></a>

### GetTimeZeroRequest







<a name="dcs.GetTimeZeroResponse"></a>

### GetTimeZeroResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| time | [double](#double) |  |  |





 

 

 

 



<a name="trigger.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## trigger.proto



<a name="dcs.ExplosionRequest"></a>

### ExplosionRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| position | [Position](#dcs.Position) |  |  |
| power | [uint32](#uint32) |  |  |






<a name="dcs.GetUserFlagRequest"></a>

### GetUserFlagRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| flag | [string](#string) |  |  |






<a name="dcs.GetUserFlagResponse"></a>

### GetUserFlagResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| value | [uint32](#uint32) |  |  |






<a name="dcs.IlluminationBombRequest"></a>

### IlluminationBombRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| position | [Position](#dcs.Position) |  | The altitude of Illumination Bombs is meters above ground. Ground level will be calculated server-side |
| power | [uint32](#uint32) |  |  |






<a name="dcs.MarkToAllRequest"></a>

### MarkToAllRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| text | [string](#string) |  |  |
| position | [Position](#dcs.Position) |  |  |
| read_only | [bool](#bool) |  |  |
| message | [string](#string) |  |  |






<a name="dcs.MarkToAllResponse"></a>

### MarkToAllResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [uint32](#uint32) |  |  |






<a name="dcs.MarkToCoalitionRequest"></a>

### MarkToCoalitionRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [uint32](#uint32) |  |  |
| text | [string](#string) |  |  |
| position | [Position](#dcs.Position) |  |  |
| coalition | [Coalition](#dcs.Coalition) |  |  |
| readOnly | [bool](#bool) |  |  |
| message | [string](#string) |  |  |






<a name="dcs.MarkToCoalitionResponse"></a>

### MarkToCoalitionResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [uint32](#uint32) |  |  |






<a name="dcs.MarkToGroupRequest"></a>

### MarkToGroupRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [uint32](#uint32) |  |  |
| text | [string](#string) |  |  |
| position | [Position](#dcs.Position) |  |  |
| group_id | [uint32](#uint32) |  |  |
| read_only | [bool](#bool) |  |  |
| message | [string](#string) |  |  |






<a name="dcs.MarkToGroupResponse"></a>

### MarkToGroupResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [uint32](#uint32) |  |  |






<a name="dcs.OutTextForCoalitionRequest"></a>

### OutTextForCoalitionRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| text | [string](#string) |  |  |
| display_time | [int32](#int32) |  |  |
| clear_view | [bool](#bool) |  |  |
| coalition | [Coalition](#dcs.Coalition) |  |  |






<a name="dcs.OutTextForGroupRequest"></a>

### OutTextForGroupRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| text | [string](#string) |  |  |
| display_time | [int32](#int32) |  |  |
| clear_view | [bool](#bool) |  |  |
| groupId | [uint32](#uint32) |  |  |






<a name="dcs.OutTextRequest"></a>

### OutTextRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| text | [string](#string) |  |  |
| display_time | [int32](#int32) |  |  |
| clear_view | [bool](#bool) |  |  |






<a name="dcs.RemoveMarkRequest"></a>

### RemoveMarkRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [uint32](#uint32) |  |  |






<a name="dcs.SetUserFlagRequest"></a>

### SetUserFlagRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| flag | [string](#string) |  |  |
| value | [uint32](#uint32) |  |  |






<a name="dcs.SignalFlareRequest"></a>

### SignalFlareRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| position | [Position](#dcs.Position) |  | Altitude paramter will be ignored. Signal flares always fire from ground level which will be calculated server-side |
| color | [SignalFlareRequest.FlareColor](#dcs.SignalFlareRequest.FlareColor) |  |  |
| azimuth | [uint32](#uint32) |  |  |






<a name="dcs.SmokeRequest"></a>

### SmokeRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| position | [Position](#dcs.Position) |  | Altitude paramter will be ignored. Smoke always eminated from ground level which will be calculated server-side |
| color | [SmokeRequest.SmokeColor](#dcs.SmokeRequest.SmokeColor) |  |  |





 


<a name="dcs.SignalFlareRequest.FlareColor"></a>

### SignalFlareRequest.FlareColor
Putting this inside the request because we cannot
have the same enum value in the same package.

| Name | Number | Description |
| ---- | ------ | ----------- |
| GREEN | 0 |  |
| RED | 1 |  |
| WHITE | 2 |  |
| YELLOW | 3 |  |



<a name="dcs.SmokeRequest.SmokeColor"></a>

### SmokeRequest.SmokeColor
Putting this inside the request because we cannot
have the same enum value in the same package.

| Name | Number | Description |
| ---- | ------ | ----------- |
| GREEN | 0 |  |
| RED | 1 |  |
| WHITE | 2 |  |
| ORANGE | 3 |  |
| BLUE | 4 |  |


 

 

 



<a name="unit.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## unit.proto



<a name="dcs.GetRadarRequest"></a>

### GetRadarRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |






<a name="dcs.GetRadarResponse"></a>

### GetRadarResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| active | [bool](#bool) |  |  |
| target | [Target](#dcs.Target) |  |  |






<a name="dcs.GetUnitDescriptorRequest"></a>

### GetUnitDescriptorRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |






<a name="dcs.GetUnitDescriptorResponse"></a>

### GetUnitDescriptorResponse
TODO fill these in as and when we need em


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| attributes | [string](#string) | repeated |  |






<a name="dcs.GetUnitPlayerNameRequest"></a>

### GetUnitPlayerNameRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |






<a name="dcs.GetUnitPlayerNameResponse"></a>

### GetUnitPlayerNameResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| player_name | [string](#string) | optional |  |






<a name="dcs.GetUnitPositionRequest"></a>

### GetUnitPositionRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |






<a name="dcs.GetUnitPositionResponse"></a>

### GetUnitPositionResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| position | [Position](#dcs.Position) |  |  |





 

 

 

 



<a name="world.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## world.proto



<a name="dcs.GetAirbasesRequest"></a>

### GetAirbasesRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| coalition | [Coalition](#dcs.Coalition) | optional |  |






<a name="dcs.GetAirbasesResponse"></a>

### GetAirbasesResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| airbases | [Airbase](#dcs.Airbase) | repeated |  |






<a name="dcs.GetMarkPanelsRequest"></a>

### GetMarkPanelsRequest







<a name="dcs.GetMarkPanelsResponse"></a>

### GetMarkPanelsResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mark_panels | [MarkPanel](#dcs.MarkPanel) | repeated |  |





 

 

 

 



## Scalar Value Types

| .proto Type | Notes | C++ | Java | Python | Go | C# | PHP | Ruby |
| ----------- | ----- | --- | ---- | ------ | -- | -- | --- | ---- |
| <a name="double" /> double |  | double | double | float | float64 | double | float | Float |
| <a name="float" /> float |  | float | float | float | float32 | float | float | Float |
| <a name="int32" /> int32 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint32 instead. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="int64" /> int64 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint64 instead. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="uint32" /> uint32 | Uses variable-length encoding. | uint32 | int | int/long | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="uint64" /> uint64 | Uses variable-length encoding. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum or Fixnum (as required) |
| <a name="sint32" /> sint32 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int32s. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sint64" /> sint64 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int64s. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="fixed32" /> fixed32 | Always four bytes. More efficient than uint32 if values are often greater than 2^28. | uint32 | int | int | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="fixed64" /> fixed64 | Always eight bytes. More efficient than uint64 if values are often greater than 2^56. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum |
| <a name="sfixed32" /> sfixed32 | Always four bytes. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sfixed64" /> sfixed64 | Always eight bytes. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="bool" /> bool |  | bool | boolean | boolean | bool | bool | boolean | TrueClass/FalseClass |
| <a name="string" /> string | A string must always contain UTF-8 encoded or 7-bit ASCII text. | string | String | str/unicode | string | string | string | String (UTF-8) |
| <a name="bytes" /> bytes | May contain any arbitrary sequence of bytes. | string | ByteString | str | []byte | ByteString | string | String (ASCII-8BIT) |

