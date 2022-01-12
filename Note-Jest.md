
Invalid value for prop css on <div> tag when running Jest #1759

```
{
    "presets": [
        "@babel/preset-react",
        [
            "@babel/preset-env",
            {
                "targets": {
                    "node": "current"
                }
            }
        ],
        "@babel/preset-typescript",
        "@emotion/babel-preset-css-prop"
    ],
    "plugins":["@emotion"]
  }
```