## Simple animation
In the gfx source file, in the section drawing in the main pane (look for `if (i_idPane == m_idPane)`), add the following code

    glPushMatrix(); // stores the current transform matrix so that we can recall it later for other users
    glColor4d(0.0,0.0,1.0,1.0); //<- Sets color to blue
    glTranslated(0.5,0.5,0.0); // <- sets coordinate origin to middle of window (vertically) and somewhere to the right of the left edge of the window
    glScaled(0.5,0.5,0.5); // <- will make the path that the object traces out to have a radius of '0.5': the object should just touch the top and bottom of the window
    glTranslated(sin(m_dTimer),cos(m_dTimer),0.0); // move to local coordinate on the circle based on timer; will to a circle in 6.28 (2 pi) seconds
    glScaled(0.01,0.01,0.01); // this scaling make the subsequent object that is drawn small (0.01 in local coordinates)
    glBegin(GL_TRIANGLE_FAN); // we will draw a triangle fan
        glVertex3d(0,0,0); // first vertex (center of the fan) at local coordinate 0,0,0
        glVertexList(g_vEllipse); // using the predefined list of coordinates in Ellipse (really a circle), draw the edges of the circle as vertices of the triangle fan
    glEnd(); // done drawing
    glPopMatrix(); // undoes the matrix transforms (scale, translate) that we have done 

After compiling and executing, you should see a small blue circle doing circles on screen

## Exercises

1. Change the color of the moving circle to red.

2. Move the center of the circle to the true center of the screen (will need to make use of `Get_Pane_Aspect_Ratio`).

3. Make the circle move in an ellipse with a = 0.50, b = 0.25.  (Hint: there are two ways to do this, but only one that doesn't warp the little circle).

4. Change the speed at which the circle moves, such that it completes an orbit in 30s.

5. Change the color of the moving circle as it moves, such that it is red in quadrant I, green in II, blue in III, and black in IV.
