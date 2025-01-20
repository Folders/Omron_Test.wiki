# Titre 1

Les entrées sont :
|Name|Type|Comment|
|---|---|---|
|myTruc|OBJ_TRUC|Main object|
Enabled|BOOL|Use the object|
Commissioning|BOOL|Put object in commissioning mode|


## Titre 1.1

Here is a simple flow chart:

```mermaid
graph LR;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```


# Titre 2

```mermaid
sequenceDiagram
    Alice->>John: Hello John, how are you?
    John-->>Alice: Great!
    John ->>Pierre: Test ?
    Alice-)John: See you later!
```

## Titre 3
```stl
solid cube_corner
  facet normal 0.0 -1.0 0.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 1.0 0.0 0.0
      vertex 0.0 0.0 1.0
    endloop
  endfacet
  facet normal 0.0 0.0 -1.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 0.0 1.0 0.0
      vertex 1.0 0.0 0.0
    endloop
  endfacet
  facet normal -1.0 0.0 0.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 0.0 0.0 1.0
      vertex 0.0 1.0 0.0
    endloop
  endfacet
  facet normal 0.577 0.577 0.577
    outer loop
      vertex 1.0 0.0 0.0
      vertex 0.0 1.0 0.0
      vertex 0.0 0.0 1.0
    endloop
  endfacet
endsolid
```

![Mon image](https://github.com/Folders/Omron_Test/blob/master/Documents/images/doors/config.png)


Et pour l'état:

![Mon image](https://github.com/Folders/Omron_Test/blob/master/Documents/images/state/config.png)

# Titre 3
