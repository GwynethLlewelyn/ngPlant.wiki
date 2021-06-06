Prev:[Modeling](Modeling.md)

# General description

In some applications simple 2D images may be used instead of 3D models without reducing scene quality. Realistic 3D models of plants may have thousands of polygons and it would not be very wise to use such complex models for trees which are located far away from camera - simple rectangle with texture may be used instead. In old 3D games the most frequently used technique for rendering plants and trees was **billboarding** - rendering simple rectangle with transparent texture which is always faced toward viewer. This method is not obsolete now - it is still used in many applications.

With **ngpshot** utility you can create images of designed plants from different points of view with (optional) transparent background. These images may be used as a texture for billboarded rectangles, or for creating different levels of details where nearest plants are rendered as a true 3D model, while plants in background are rendered using these textures. Or even more - you can use ngPlant to model not full plant, but only several levels of branches, create images with **ngpshot** and then model full plant and use these images as a texture at some branch level. This will increase quality of your model without huge grow of vertex/polygon count.

**ngpshot** supports rendering with user-provided **GLSL** shaders. Two ready-to-use shader programs allow to create color image or normal map of the plant model.

# Usage

```bash
ngpshot [options] {_modelfile_} {_imagefile_}
```

Supported options are:

| Option       | Description                                                  |
| :----------- | :----------------------------------------------------------- |
| -h           | Display usage information.                                   |
| -t *path*    | Sets texture search path to *path*. By default **ngpshot** search textures in current directory. |
| -s *size*    | Sets the image size to *size* x *size* (256x256 by default). |
| -b *RRGGBB*  | Sets background color to *RRGGBB*. *RRGGBB* must be a string consisting of six hexadecimal digits. If this option is not used, image will have transparent background. |
| -x *degrees* | Rotates model by *degrees* around X axis.                    |
| -y *degress* | Rotates model by *degrees* around Y axis. Note that order of rotation is: rotate around Y axis and after that - around X axis. |
| -l *LOD*     | Sets rendering level of detail to *LOD* (1.0 by default).    |
| -vs *name*   | Use GLSL vertex shader from file *name* for rendering.       |
| -fs *name*   | Use GLSL fragment shader from file *name* for rendering.     |
| -o auto      | Sets off-screen rendering method (pbuffer or pixmap) to be automatically chosen. |
| -o pixmap    | Selects pixmap method to be used for off-screen rendering.   |
| -o pbuffer   | Selects pbuffer method to be used for off-screen rendering.  |

*shaders* directory contains two shader programs (two vertex-fragment shader pairs). *ngplant_default_vs.glsl* and *ngplant_default_fs.glsl* shaders may be used to generate color image of plant and *ngpshot_nor_vs.glsl* and *ngpshot_nor_fs.glsl* shaders may be used to create normal map.

Prev:[Modeling](Modeling.md)