
# resets

## outline
```css
outline: 1px solid;
```

|    |   |       |
|----|---|-------|
|outline  |   |       |
|         | - | transparent|
|         | - | 0|

## list
```css
list-style-type: none;
```
|    |  
|----|
| list  |  

## link
```css
text-decoration: none;
```
|    |  
|----|
| link  |  

# utilities
## margin
```css
margin-right: auto;
margin-left: auto;
```

|    | 
|----|
|center|

|    |   |       |
|----|---|-------|
| mt | - | auto  |
| mr |   |       |  
| mb |   |       | 
| ml |   |       |

## aspect-ratio
```css
padding-bottom: 75%;
```

|    |   |  proportion     |
|----|---|-------|
| ratio | | |
| ratio | -  | 9x16 |  
| |   | 4x3 | 
| |  | 6x4 |
| |  | 8x5 |
| |  | 7x5 |
| |  | 1x1 |
| | | object |

# debug
``` css
outline: 1px solid orange;
```
| | | | | |
|-- | -- | -- | -- | -- |
|debug | | | | |
|      | -|white | | |
|      | -|black | | |
|      | -|grid | | |
|      | -|grid |- | 16|

## background-color
```css
background-color: #000000;
```

| | |color |
|-- | -- | -- |
| bg |-|black|
| | | transparent|

## text-color
```css
color: #000000;
```

| | |color |
|-- | -- | -- |
| c |-|black|
| | | transparent|

## opacity
```css
opacity: 0.1;
```

| | | 10-100|
|-- | -- | -- |
| o |-|10|


# grayscale
## text-color

### black
```css
 color: rgba(0, 0, 0, 0.1);
```

| | | | | 10-90|
|-- | -- | -- | -- | -- |
| c |-|black|-| 10 |


### white
```css
color: rgba(255, 255, 255, 0.1);
```

| | | | |10-90 |
|-- | -- | -- | -- | -- |
| c |-|white|-| 10 |




## background-color

### black
```css
background-color: rgba(0, 0, 0, 0.1);
```

|   |    |    |    | 10-90  |
|-- | -- | -- | -- | --  |
| bg |-|black|-| 10 |


### white
```css
background-color: rgba(255, 255, 255, 0.1);
```

| | | | | 10–90 |
|-- | -- | -- | -- | -- |
| bg |-|white|-| 10 |

# gradients
```css
background-image: linear-gradient(#4570B0, #0081C2);
```

# background
##  background-position
```css
 background-repeat: no-repeat;
 background-position: top center;
```

|   |    |    | 
|-- | -- | -- | 
| bg | - | top |
|    |   | right |
|    |   | left |
|    |   | bottom |
|    |   | center |

##  background-size
|   |  
|-- |
|cover |
|contain |

# borders
|   |     |  style  |    | width  |  | color |
|  -- |  -- |  --  |  --  | --  | -- | -- |
| ba |-|solid |-|1|-|black|
| bt | |dashed| |2| |     |
| br | |dotted| |3| |     |
| bb | |      | | |-|     |
| bl | |      | | |-|     |
| bv | |      | | |-|     |
| bh | |      | | |-|     |

| | | |
| -- |--  |--  |
|ba|-|none|
|bt| |    |
|br| |    |
|bb| |    |
|bl| |    |


# layout

## clear
|  |
| -- |
|cl|
|cr|
|cb|
|cn|

## floats

|  |
| -- |
|fl|
|fr|
|fn|

## overflow
|  |  |  |
|--|--|--|
|overflow|-|visible|
|        |  |hidden|
|        |  |scroll|
|        |  |auto|

## overflow xy
|  |  |  | | |
|--|--|--|--|--|
|overflow|-|x|-|visible|
|        | |y| |hidden|
|        | | | |scroll|
|        | | | |auto|

## vertical-align
|  |  |  |
|--|--|--|
|v |-|base|
|v |-|mid|
|v |-|top|
|v |-|bottom|

## z-index
|  |  |  | -10 – 10 |
|--|--|--|--|
|z |- |- |10|
|  |- |  |10|

|  |  | global |
|--|--|--|
|z|-|999|
|z|-|9999|
|z|-|max|
|z|-|inherit|
|z|-|unset|

## position
|  | 
|--| 
| static |
| relative |
| absolute |
|fixed |

## display

|  | 
|--|
|dn|
|di|
|db|
|dib|

## display table
|  | 
|--|
|dit|
|dt|
|dtc|

|  |  |  | | |
|--|--|--|--|--|
|dt|-|row|  |      |
|dt|-|row|- |group |
|dt|-|column|  |      |
|dt|-|column|- |group |
|dt|-|      | -| fixed |

### flexbox
|    |
|--  |
|flex|


|    |  |  |
|--  |--|--|
|flex|- | row |
|    |  | column |

|  |  |  |  |  |
|--|--|--|--|--|
|flex|- | wrap |   |         |
|    |  |      | - | reverse |
|    | | nowrap |   |         |
|    |  |      | - | reverse |

|  |  |  |
|--|--|--|
|self|-|start|
|     | |end|
|     | |center|
|     | |baseline|
|     | |stretch|

|  |  |  |
|--|--|--|
|justify|-|start|
|     | |end|
|     | |center|
|     | |between|
|     | |around|
|     | |evenly|

|  |  |  |
|--|--|--|
|content|-|start|
|     | |end|
|     | |center|
|     | |between|
|     | |around|
|     | |evenly|
|     | |stretch|

|  |  |  |  | 1-9 |
|--|--|--|--|--|
| flex | - | basis | - | 1 |

|  |  |  |  | 1/0 |
|--|--|--|--|--|
| flex | - | grow | - | 0 |
| flex | - | shrink | - | 0 |

|  |  | 1-10 |
|--|--|--|
|order  | - |1  |
|order  | - |last  |

# box-shadow

|  |  |  |  | |
|--|--|--|--|--|
| shadow |-  |small  |  | |
| shadow |-  |medium  |  | |
| shadow |-  |large  |  | |
| shadow |-  |extra  |- | large|

# Sizes

## height

rem

|  | 1-9 |
|--|--|
| h |1 |

percent

|  |  | 10-100 |
|--|--|--|
| h | - |10 |

viewport

|  |  | 10-100 |
|--|--|--|
| vh | - |10 |


|  |  |  |  |  |
|--|--|--|--|--|
|min  | - | h | - | 100 |
|min  | - | vh | - |  |

|  |  |  |  
|--|--|--|
| h |-  | auto | 
| h |-  | inherit | 

## width

rem

|  | 1-9 |
|--|--|
| w |1 |

percent

|  |  | 10-100 |
|--|--|--|
| w | - |10 |

viewport
|  |  | 10-100 |
|--|--|--|
| vw | - |10 |


|  |  |  |  |  |
|--|--|--|--|--|
|w  | - | third |   |       |
|w  | - | two   | - |thirds |

|  |  |  |  
|--|--|--|
| w |-  | auto | 

## max-widths

rem

|  | 1-9 |
|--|--|
| mw |1 |

|  |  |  |  
|--|--|--|
| mw |-  | 100 | 
| mw |-  | none | 

# spaces

## coordinates

|  |  |0-9 |
|--|--|--|
| top   |- |0|
| right |  | |
| bottom |  | |
| left |  | |

| | | | |
|--|--|--|--|
|absolute|-|-|fill|

## padding

|  |0–9  | 
|--|--|
|pa|0|
|pt| |
|pr| |
|pb| |
|pl| |
|pv| |
|ph| 

## margin

|  |0–9  | 
|--|--|
|ma|0|
|mt| |
|mr| |
|mb| |
|ml| |
|mv| |
|mh| |

## negative margins

|  |  |  |0–9  |
|--|--|--|--|
|na  | -| -|0 |
|nt  |  |  |  |
|nr  |  |  |  |
|nb  |  |  |  |
|nl  |  |  |  |

## white space

|  |
| -- |
| nowrap |
| pre |

# transform

rotate

|  |  | |
|--|--|--|
|rotate  | - |33 |
|        |   |45 |
|        |   |60 |
|        |   |90 |
|        |   |135 |
|        |   |180 |
|        |   |225 |
|        |   |270 |
|        |   |315 |

|  |  | | | |
|--|--|--|--|--|
|translate  | - |x |-|50|
|           |   |y | |  |

|  |  | | | | |
|--|--|--|--|--|--|
|translate  | - |x |-|-|50|
|           |   |y | |  | |

# typography

## font-weight
|  |  |100–900 |
|--|--|--|
| fw | - |100 |

| |
|--|
|normal|
|b|


## font-style

| |
|--|
|i|

## text-decoration
|  |  | |
|--|--|--|
| strike |  | |
| underline |  | |
| no | - | underline |

## text-transform

| |
|--|
|ttc|
|ttu|
|ttl|
|ttn|

## text-align
| |
|--|
|tl|
|tr|
|tc|
|tj|

## letter-spacing
|  |  | |
|--|--|--|
| ls | - | tight|
| ls | - | tracked|
| ls | - | mega|

## word-spacing
|  |  | |
|--|--|--|
| ws | - | tight|
| ws | - | tracked|
| ws | - | mega|

## line-height
|  |  | |
|--|--|--|
| lh | - | solid|
| lh | - | title|
| lh | - | copy|

## word-break

|  |  | |
|--|--|--|
| word | - | normal|
| word | - | wrap|
| word | - | nowrap|


## font-size
|  |  | | | |
|--|--|--|--|--|
| f |-  | x| -| small|
| f |   |  | -| small|
| f |   |  | -| base|
| f |   |  | -| medium|
| f |   |  | -| large|
| f | -  | x | -| large|
| f | -  | xx | -| large|
| f | -  | xxx | -| large|
| f |   |  | -| mega|

## measure

|  |  | |
|--|--|--|
| measure | - | normal|
| measure | - | narrow|
| measure | - | wide|

## helpers

|  |  | |
|--|--|--|
| indent |  | |
| small |-  |caps |
| truncate |  | |

