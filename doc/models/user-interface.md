
# User Interface

*This model accepts additional fields of type Object.*

## Structure

`UserInterface`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `border_radius` | `String` | Optional | Border Radius, Allowed Values - Number, Chars, SPACE, Percentage(%), DOT(.),<br>Example '25px 10px 25px 10px'; '2em 1em 0.5em 3em'<br><br>**Constraints**: *Maximum Length*: `19` |
| `theme` | `String` | Optional | UI Theme Name/Design Name - Allowed Chars: Alpha Numeric, Dot (.), Hyphen (-), Underscore (_)<br><br>**Constraints**: *Maximum Length*: `19` |
| `color` | [`Color`](../../doc/models/color.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
user_interface = UserInterface.new(
  border_radius: 'borderRadius8',
  theme: 'theme6',
  color: Color.new(
    border: 'border0',
    border_selected: 'borderSelected2',
    button: 'button8',
    button_text: 'buttonText8',
    checkbox: 'checkbox6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

