### Create a standard hologram
```
hologram create <message> <yPosition> (Note: You can use _'s for spaces.)
```

You can use this command to create holograms. The <>'s represent the arguments you have to provide. Hologram's text color is white by default.

### message 

The name of your hologram as well as the text it will display (will be replaced with a different system in the future).

### yPosition

The number you want to use for the Y position of your hologram.

## Create a multi-line hologram
```
mlhologram create <line1> <line2> <line3> <yPos> <scale> (Note: The holograms will start at the given yPos and decrease from there)
```

### scale 

The distance each hologram will be from one another compared to the initial yPosition given.

### line1, line2, line3

The multi-line hologram supports the creation of up to three lines of holograms. There is color and space support for all lines. 

### holocolors 

```
holocolors 
```

Sends all supported colors and their color codes in chat. 


### Delete a hologram 
```
hologram delete <message>
```

### message 

This will delete any hologram that contains the string you input for message. This is just a temporary deletion method and will be replaced with a better system in the future.