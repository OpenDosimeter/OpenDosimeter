# Faceted case for OpenDosimeter

Designed by [Jungsoo Lee](https://github.com/asqwee0327) for the Revision 2 board.

<img src="case.png" width="640" alt="Rendering of two white cases with orange and lime green controls">

I'm an industrial design student. When I built my OpenDosimeter, the first thing I wanted to change was the side button. I found it a little hard to press, so I made it bigger and gave it a long, rounded face. I also noticed the board and the OLED screen could shift around a bit, so I added small supports inside the case to hold them in place.

I had a little fun with the button and slider colors in the render. You can print all four pieces in one color.

If you need to reach the debug pins with the case closed, I'd use the [original case](../). This one covers them.

## What I printed

Open [OpenDosimeter.stl](OpenDosimeter.stl) in your slicer at 100% scale (mm). From left to right, you'll see the front, the back, the side button, and the power slider. They're already laid out for printing. If you'd like to change the design, here's my [Autodesk Fusion file](OpenDosimeter.f3d).

I used a Bambu Lab P2S with white PLA. My first layer was 0.2 mm, and so was every layer after that. I left pretty much everything else at the default settings. I figured the less you have to change in the slicer, the easier it is to give this a try.

I tried to make the parts printable without supports. If your slicer flags an overhang, I'd try **Tree (auto)**.

## How I put it together

<img src="exploded-view.png" width="520" alt="Exploded CAD view with the front shell on the left, the screen and board in the middle, and the back on the right. The two orange parts are the button and slider.">

1. Lay the front half face down. Set the OLED into the window, screen down, so the little posts fit through the mounting holes.
2. Fit the battery between the screen and the board as shown above. Line up the OLED pins with the connector on the board. I find it easier to check them from the side before pressing the board into place.
3. Fit the long button into the side opening. The little bump on the inside should face the switch on the board. The smaller piece goes at the bottom, with the switch lever between the two little tabs on the slider.
4. Check that the battery wires are clear of the edges, then press the two halves together. Try the side button and the slider before you reach for a screwdriver.

## Do I need the four screws?

If the case holds together snugly, you can leave them out. If you'd like a firmer fit, I made room for four **M2 x 13 mm** screws in the back.

Before you put the back on, try slipping a screw through each of the four holes. If it slides through, leave that hole as it is. If one is a little tight, you can turn a 2.2 mm drill bit by hand to clear it out with the back off the case. Leave the smaller holes in the front alone. That's where the screws grip.

**Go easy on the screws.** If you tighten them too much, the side button can get hard to press. Give each screw a little turn, then try the button again. If it feels stiffer than it did without the screws, loosen them a bit.
