## Properties

| Name | Type | Description |
|-|-|-|
| dbName | string | Name of .json db |
| db | table | DB that contains all emojis. |
| aliases | table | Assoc, pairs: "alias" => "uid" |
| assets | table | List of all assets available for this db |
| raw | string | Url to directory with assets |

----

### Constructor(repo, dbName, defaultAssets, branch)
| Parameter | Type | Optional |
|-|-|:-:|
| repo | string | ❌ |
| dbName | string | ❌ |
| defaultAssets | string | ✔ |
| branch | string | ✔ |

Gets the emojis from db
*This method may make an HTTP request.*

```lua
local emoji_lua = include("emoji.lua")
local emojis = emoji_lua("Be1zebub/Emoji.lua", "emoji", "emoji/noto", "master") -- from "gtihub.com/Be1zebub/Emoji.lua", get db "emoji", set default assets pack "emoji/noto", from branch "master"
```

**Returns:** [[Emojis]]

----

### Emojis:Lookup(alias)

| Parameter | Type | Optional |
|-|-|:-:|
| alias | string | ❌ |

Lookups emoji from db, returns as [[Emoji]] instance.
*This method only operates on data in memory.*

`":airplane:" > Emote("emoji", "2708-fe0f")`

**Returns:** [[Emoji]]

----

### Emojis:Search(query, isPattern, storage)

| Parameter | Type | Optional |
|-|-|:-:|
| query | string | ❌ |
| isPattern | boolean | ✔ |
| storage | table | ✔ |

Search emojis in db.
*This method only operates on data in memory.*

`"thumb" > {Emote("emoji", "1f44d"), Emote("emoji", "1f44e")}`

**Returns:** table - [[Emoji]] list

----

### Emojis:Parse(text)

| Parameter | Type | Optional |
|-|-|:-:|
| text | string | ❌ |

Parse emotes from text
*This method only operates on data in memory.*

`":wave: world! I love :new_moon:️" > {Emoji("emoji", "1f44b"), "world! I love", Emoji("emoji", "1f311")}`

**Returns:** table - that contents text-parts & [[Emoji]]'s

----