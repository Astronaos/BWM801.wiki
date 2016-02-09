There are two parts to creating a button: defining the button for the user interface, and drawing the button.

## User Interface

1. Define a new ID named `TEST_BUTTON` for the button.  This may be done using a #define with a unique value, an enum, or just a variable with a unique integer.  The `button_id` enum defined in Template.hpp is a convenient place to do this.

2. Add the new button to the button map (`m_mMain_Pane_Buttons`) for the main pane.  This is typically done in the `gfx_reshape` function in the `gfx` source file.  You will need to specify a button shape (right now `ELLIPSE` and `RECTANGLE` are the two possible shapes, position, size, and the ID (`TEST_BUTTON`).  The map uses the ID as the key.

3. In the timer event processing loop, add an event processing item for the `TEST_BUTTON` case.

4. Set the button state to the opposite of it's current value.

    * Example:

            case TEST_BUTTON:
                m_mMain_Pane_Buttons[TEST_BUTTON].Set_State(m_mMain_Pane_Buttons[TEST_BUTTON].Get_State() == 1 ? 0 : 1);
                break;


## Graphics

In the button drawing loop in `gfx`, add code to draw the button.  The loop automatically shifts to the button position and scales to the size that you specify when defining the button in the map.

* Example code to draw a rectangular button with a blue circle on it

        case TEST_BUTTON:
            glPushMatrix();
                // draw yellow background if off, green background if on
                if (m_mMain_Pane_Buttons[TEST_BUTTON].Get_State() == 1)
                    glColor4d(0.0,1.0,0.0,1.0); // green
                else
                    glColor4d(1.0,1.0,0.0,1.0); // yellow
                glBegin(GL_QUADS); // specify that we are drawing a quadrangle
                    glVertex3d(0.0,0.0,0.0); // origin; top-left corner
                    glVertex3d(1.0,0.0,0.0); // top-right
                    glVertex3d(1.0,-1.0,0.0); // bottom-right
                    glVertex3d(0.0,-1.0,0.0); // bottom-left
                glEnd();
                // draw black rectangle outline
                glColor4d(0.0,0.0,0.0,1.0); // black
                glBegin(GL_LINE_LOOP); // specify that we are drawing a series of lines that loops back on itself
                    glVertex3d(0.0,0.0,0.0); // origin; top-left corner
                    glVertex3d(1.0,0.0,0.0); // top-right
                    glVertex3d(1.0,-1.0,0.0); // bottom-right
                    glVertex3d(0.0,-1.0,0.0); // bottom-left
                glEnd();
                // draw blue circle
                glColor4d(0.0,0.0,1.0,1.0); // blue
                glTranslated(0.5,-0.5,0.0); // move origin to middle of button
                glScaled(1.0/pdSize.m_tX,1.0/pdSize.m_tY,1.0); // undoes scaling to button size
                glScaled(1.0/dSize,1.0,1.0); // undoes scaling to pane aspect ratio
                glScaled(0.5*pdSize.m_tY,0.5*pdSize.m_tY,1.0); // scales to button height
                glBegin(GL_TRIANGLE_FAN);
                    glVertex3d(0.0,0.0,0.0);
                    glVertexList(g_vlEllipse);
                glEnd();
            glPopMatrix();
            break;