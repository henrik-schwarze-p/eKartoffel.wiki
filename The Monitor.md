It is possible to use one microcontroller with eKartoffel to perform many tasks concurrently. For example, you could have one microcontroller measuring the PHs of 4 aquariums. As said before, the philosophy of eKartoffel is to write one app that measures the PH of one aquarium, and then have 4 instances of this app running concurrently.

The problem that arouses is how to show the information of all probes concurrently. If each instance is independent, and has no access to the others, how can you consolidate all the information in one screen?

The answer is the use of the Monitor app.

![](images/monitor.png)

The Monitor app asks each instance which information they want to show in a small portion of the screen (that is already small).

# Then monitor function

This function has to be implemented by each app that wants to show it state in the monitor. For example, the Water Alarm app shows a color rectangle in the monitor. Green if water is not being touch, red if it is.

```c
void monitor(int x, int y, int w, int h) { <1>
    if (!configured()) { <2>
        setPrintX(x + margin);
        setPrintY(y + margin);
        setColor(colorWhite);
        drawString(PSTR("Not Configured"), x + margin, y + margin);
    }
    fillRect(x, y, w, h); <3>
    setColor(colorRed); <4>
    if (!touching())
        setColor(colorGreen);
    fillRect(x + 5 _ margin, y + 2 _ margin, w - 10 _ margin, h - 4 _ margin);
}
```

1. The parameters represent a rectangle in the screen (x,y,x+w,y+h). Normally, the screen is splitted in 4 parts, but this could change in the future.
2. If the instance is not configured (this is internal to this app), the message "Not configured" is shown in the monitor.
3. The whole area is filled with the default background color
4. A smaller rect is drawn, representing if water is being touched. `touching()` is a function that looks at the value of a digital port, connected to the water sensor.
