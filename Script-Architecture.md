# Script architecture
Scripts will use JSON, not XML.

Here is an example script.
```javascript
{
  "screens":
  [
    "This is a screen",
    [
      "This is a screen with a ",
      {
        "prompt":"thing",
        "default":"problem"
      },
      ", and another ",
      {
        "prompt":"positive thing",
        "default": "plum bucket"
      }
    ]
  ]
}
```