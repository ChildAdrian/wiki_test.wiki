1. Introduction

Welcome to the [repository](https://github.com/AdrianPanGithub/HoudiniEngineForUnreal) for the Houdini Engine For Unreal Plugin.

This plug-in is the complete remaster of the official Houdini Engine For Unreal from zero, with similar usages but up to 2x - 15x faster data I/O performance compared to the latest official plug-in, native World-Partition support and much more functionalities optimized for making procedural landscape and city toolset. Moreover, this plug-in provides a set of C++ API to define your own unreal classes and assets I/O translators (See [HoudiniPCGTranslator](https://github.com/AdrianPanGithub/HoudiniPCGTranslator) and [HoudiniMassTranslator](https://github.com/AdrianPanGithub/HoudiniMassTranslator))

As the usage is similar, [Official Documentation](https://www.sidefx.com/docs/houdini/unreal/) is also available for this plug-in. But there are still a lot of things are different. For the concrete usage of this plug-in, please see this documentation below, also see Resources/houdini/otls/examples and Source/HoudiniEngine/Public/HoudiniEngineCommon.h

2. Input

> Curve Input

![curve_input_panel_widget](https://github.com/user-attachments/assets/95ba604f-caff-4bf3-a425-54bac111979c)

There is a huge difference between official curve input.
- Press "Draw" button to start curve drawing.
- Mouse click in viewport to draw points.
- Press "Enter" to end curve drawing.
- After curve drawing started, "Shift" pressing to freehand drawing, "Ctrl" pressing to draw a branch (point selected).
- After curve drawing terminated, right click curve in viewport