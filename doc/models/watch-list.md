
# Watch List

*This model accepts additional fields of type Object.*

## Structure

`WatchList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `matches` | [`Array[Match]`](../../doc/models/match.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
watch_list = WatchList.new(
  matches: [
    Match.new(
      addresses: [
        'addresses8'
      ],
      sanction_list: 'sanctionList4',
      aliases: [
        'aliases0',
        'aliases1',
        'aliases2'
      ],
      programs: [
        'programs3',
        'programs4'
      ],
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

