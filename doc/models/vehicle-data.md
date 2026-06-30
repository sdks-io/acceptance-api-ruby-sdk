
# Vehicle Data

*This model accepts additional fields of type Object.*

## Structure

`VehicleData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `connector_type` | `String` | Optional | This field will contain connector type values for electric vehicle transactions.<br><br>Possible Values:<br>001 (AC - J1772 Type 1)<br>002 (AC - Mennekes - Type 2)<br>003 (AC - GB/T)<br>100 (DC - CCS1)<br>101 (DC - CHAdeMO)<br>102 (DC - CCS2)<br>103 (DC - GB/T)<br>200 (NACS – Tesla)<br><br>**Constraints**: *Maximum Length*: `3` |
| `charging_reason_code` | `String` | Optional | This field will contain charging reason code values for electric vehicle transactions.<br><br>Possible Values:<br>010 (Other Error)<br>011 (Connector Lock Failure)<br>012 (EV Communication Error)<br>013 (Ground Failure)<br>014 (High Temperature)<br>015 (Internal Error)<br>016 (Over Current Failure)<br>017 (Over Voltage)<br>018 (Power Meter Failure)<br>019 (Power Switch Failure)<br>020 (Reader Failure)<br>021 (Reset Failure)<br>022 (Under Voltage)<br>023 (Weak Signal)<br>100 (No Error)<br>200 (Payment Related Error)<br><br>**Constraints**: *Maximum Length*: `3` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
vehicle_data = VehicleData.new(
  connector_type: 'connectorType4',
  charging_reason_code: 'chargingReasonCode0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

