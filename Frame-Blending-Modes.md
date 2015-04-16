"Blend modes" are rules which describe how multiple images layered on top of each other are combined into one final picture (in Frogatto, any sprite being drawn onto the screen is of course being layered on top of any tiles or background images behind it).  Setting a special blending mode is often used for special lighting/shadowing effects, or to make a graphic that represents a partly translucent material (like glass or liquid) appear to _be_ that material by changing how the things seen through it appear.  These are a fairly common concept in digital imaging, which are also seen in programs like Photoshop et al; in Anura, we're able to do this in realtime using hardware accelerated OpenGL.  General principles behind this is are described in a wikipedia article here:  http://en.wikipedia.org/wiki/Blend_modes



Within an animation frame of a custom_object, you can have fields variously containing named blend rules such as the following:

`
blend: "add",
blend: "alpha_blend",
blend:["src_alpha","one_minus_src_alpha"],
`

Or you can change the blend equation:

`
blend_equation: "add", or blend_equation: "subtract", or if you want different rgb and alpha equations do blend_equation:["add","subtract"]
`

You can also choose the rules for texture address modes.  A texture address mode specifies what to do when you access the texture outside the co-ordinate range of the texture. So the options are `clamp` - use the value at the edge of the texture. `wrap` - use the value modulo the texture size, `border` - use the given border_color (defaults to white) and `mirror` - reflect the co-ordinate back across the appropriate axis.  In place of simply `image: "some_file.png",` you can have:

`
image: {image:"some_file.png", address_mode:"border", border_color:"red", mipmaps:4, filtering:["linear","linear","none"]}
`

The above "texture address mode" feature was used to solve some nasty artifacting seen during development of a digital card game written in Anura, called Argentum Age.  Cards had anti-aliased edges, but the anti-aliasing didn't look smooth until we applied the following rule: "border mode with a color value of 255,255,255,1 and bi-linear filtering" to the darker textures used on the backs of the cards.


You can load multiple images with `image: [{image:"xx1.png"}, {image:"xx1_depth_map.png}],`  This is commonly used to provide separate textures to separate "texture units" on the graphics card.