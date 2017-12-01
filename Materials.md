In JavaScript three.js materials are usually setup by passing a javascript object as an argument 

```javascript
var material = new MeshPhongMaterial({"color": 0xff5533, 
                                      "specular": 0x111111, 
                                      "shininess": 200})
```

Using three.kt we instead take advantage of the built in functions apply, let, with or also.

```kotlin

val material = MeshPhongMaterial().apply {
                  color.set(0xff5533)
                  specular.set(0x111111)
                  shininess = 200.0
               })

```