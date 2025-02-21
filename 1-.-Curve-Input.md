![curve_input_panel_widget](https://github.com/user-attachments/assets/95ba604f-caff-4bf3-a425-54bac111979c)

There is a huge difference between official curve input.
1. How to draw curves?
- Press "Draw" button to start curve drawing.
- Mouse click in viewport to draw points.
- Press "Enter" to end curve drawing.
- After curve drawing started, "Shift" pressing to freehand drawing, "Ctrl" pressing to draw a branch (point selected).
2. Precisely editing.
- Press "O" to display point coordinate.
- Press "L" to display curve edge length.
3. Attribute panel
- After curve drawing terminated, right click curve in viewport
- In this panel, switch curve type (points, polygon, subdiv, bezier, interpolate) and toggle curve closed/open
- Attach your custom attribute by parameter folder (attach parm to [input name] + "_prim_attribs" folder to define curve attribute, and suffix "_point_attribs" to define point attributes)
4. Use sop node "he_convert_curves" in your own HDA to resample input curves, or do it yourself using i@curve_type and i@curve_closed input attributes