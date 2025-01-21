# Test Sanky
``` mermaid


%%{
  init: {
  "theme": "forest"
  }
}%%
sankey-beta

%% source,target,value
Electricity grid,Over generation / exports,104.453
Electricity grid,Heating and cooling - homes,113.726
Electricity grid,H2 conversion,27.14
Electricity grid,Pierre, 16
Pierre, Gauche, 12
Pierre, Droite, 30
```

## Titre 3

```mermaid
---
title: "TCP Packet"
---

%%{
  init: {
  "theme": "forest",
  "packet": {
    "bitsPerRow": "16",
    "bitWidth": "40"
  }
  }
}%%

packet-beta
0-15: "Source Port"
16-31: "Destination Port"
32-63: "Sequence Number"
64-95: "Acknowledgment Number"
96-99: "Data Offset"
100-105: "Reserved"
106: "URG"
107: "ACK"
108: "PSH"
109: "RST"
110: "SYN"
111: "FIN"
112-127: "Window"
128-143: "Checksum"
144-159: "Urgent Pointer"
160-191: "(Options and Padding)"
192-255: "Data (variable length)"

```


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

## Test du mindmap

```mermaid

%%{
  init: {
  "theme": "forest",
  "packet": {
    "bitsPerRow": "16",
    "bitWidth": "40"
  }
  }
}%%

mindmap
  root((mindmap))
    Origins
      Long history
      ::icon(fa fa-book)
      Popularisation
        British popular psychology author Tony Buzan
    Research
      On effectiveness<br/>and features
      On Automatic creation
        Uses
            Creative techniques
            Strategic planning
            Argument mapping
    Tools
      Pen and paper
      Mermaid
```


# Titre 2

```mermaid
sequenceDiagram
    autonumber
    Alice->>John: Hello John, how are you?
    loop HealthCheck
        John->>John: Fight against hypochondria
    end
    Note right of John: Rational thoughts!
    John-->>Alice: Great!
    John->>Bob: How about you?
    Bob-->>John: Jolly good!

```

![Mon image](https://github.com/Folders/Omron_Test/blob/master/Documents/images/doors/config.png)


Et pour l'état:

![Mon image](https://github.com/Folders/Omron_Test/blob/master/Documents/images/state/config.png)

# Titre 3
