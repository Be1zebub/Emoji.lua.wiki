### Emote:Path(assetPack)
| Parameter | Type | Optional |
|-|-|:-:|
| assetPack | string | ✔ |

Lookups path
*This method only operates on data in memory.*

**Returns:** string

----

### Emote:URL(assetPack)
| Parameter | Type | Optional |
|-|-|:-:|
| assetPack | string | ✔ |

Lookups url
*This method only operates on data in memory.*

**Returns:** string

----

### Emote:Download(assetPack)
| Parameter | Type | Optional |
|-|-|:-:|
| assetPack | string | ✔ |

Downloads raw image
*This method always make an HTTP request.*

**Returns:** string

----

### Emote:Material(assetPack, flags)
| Parameter | Type | Optional |
|-|-|:-:|
| assetPack | string | ✔ |
| flags | string | ✔ |

Get IMaterial from cache or download it.
*This method may make an HTTP request.*

**Returns:** [IMaterial](https://wiki.facepunch.com/gmod/IMaterial)

----