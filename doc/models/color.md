
# Color

*This model accepts additional fields of type Object.*

## Structure

`Color`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `border` | `String` | Optional | Border Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `border_selected` | `String` | Optional | Selected Border Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `button` | `String` | Optional | Button Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `button_text` | `String` | Optional | Button Text Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `checkbox` | `String` | Optional | Checkbox Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `checkbox_check_mark` | `String` | Optional | Checkbox Checkmark Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `header` | `String` | Optional | Header Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `link` | `String` | Optional | Link Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `text` | `String` | Optional | Text Color<br><br>**Constraints**: *Maximum Length*: `10` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
color = Color.new(
  border: 'border0',
  border_selected: 'borderSelected2',
  button: 'button8',
  button_text: 'buttonText8',
  checkbox: 'checkbox6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

