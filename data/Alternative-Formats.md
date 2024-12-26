
 > [[Home]] ▸ [[Introduction]] ▸ **Alternative Formats**

The [XML format](Data-Model) is the default format of Xigt, but other
formats that follow the same data model are possible. Such formats are
not currently provided by the Xigt package, so please
[create an issue](https://github.com/goodmami/xigt/issues) and explain
why it would be useful, or write your own serializer and make a pull
request.

## JSON format

One possibly useful alternative format would be JSON. Here's how it
could be done:

```json
{
  "metadata": [
    ...corpus metadata...
  ],
  "igt": [
    {
      "id": "i1",
      "tiers": [
        {
          "id": "p",
          "type": "phrases",
          "items": [
            {
              "id": "p1",
              "text": "A dog barked"
            }
          ]
        }
        {
          "id": "w",
          "type": "words",
          "@segmentation": "p",
          "items": [
            {
              "id": "w1",
              "@segmentation": "p1[0:1]"
            }
            {
              "id": "w2",
              "@segmentation": "p1[2:5]"
            }
            {
              "id": "w3",
              "@segmentation": "p1[6:11]"
            }
          ]
        }
      ]
    }
  ]
}
```

Each level is an object/dict, and allows certain keys like "id" and
"type", and others depending on their allowed content (like "metadata"
for the corpus, igt, and tier levels, "igt" for the corpus level,
"tiers" for the igt level, and so on). Attributes, including reference
attributes, are prefixed with the "@" character.
