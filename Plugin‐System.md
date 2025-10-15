# IceSL Plugin System

This is the official documentation of the IceSL plugin system. In here you will find general information of the plugin system, how to set up a framework to create a plugin and the technical specification of the interface to IceSL. Additionally, a small guide on how to create a plugin together with a break-down of the examples packaged in the source code are also featured here.

1. [The Plugin System](#general)

2. [Setting Up the Framework](#framework)

3. [Interface Specification](#specification)
   1. [Settings Interface](#settings)
   2. [Infill Plugin](#infill)
   3. [Post-processing contours Plugin](#post-processing-contours)
   4. [Post-processing Plugin](#post-processing)
   5. [Machine Code Plugin](#machinecode)
   6. [Interface Structures](#structures)

4. [Creating Your Own Plugin](#creating)
   1. [The Shared Library Interface](#sharedlibrary)
   2. [Plugin Examples](#examples)

## The Plugin System <a name="general"></a>

The plugin system allows for user-defined behavior to be executed on some of the stages of the IceSL pipeline:

![pipeline](https://github.com/icesl/icesl-documentation/blob/main/plugin-system/plugin_system_pipeline.png)

An IceSL plugin is a shared library file (`.dll` on Windows platforms and `.so` on Linux OS's). This file should be placed in the folder `icesl-plugins` which is contained in the IceSL's installation directory. The option *Use plugins* should be activated in IceSL.

![use_plugins](https://github.com/icesl/icesl-documentation/blob/main/plugin-system/use_plugin_system.png)

Plugin files are automatically picked up by IceSL at startup. They, however, could be ignored for the following two reasons:

1. Missing or incorrect shared interface functions.
2. Interface version mismatch.

To check what version of the plugin system was compiled with a particular build of IceSL, call the lua function `plugin_system_version`:

![image](https://github.com/icesl/icesl-documentation/blob/main/plugin-system/plugin_system_version.png)

Make sure you're using the latest interface as well as the latest version of IceSL.

## Setting Up the Framework  <a name="framework"></a>

1. Download and install IceSL -- [link](https://icesl.loria.fr/download/)
2. [Windows] Install Visual Studio (Community version) -- [link](https://visualstudio.microsoft.com/)
3. [Linux] Install Make
4. Install CMake -- [link](https://cmake.org/download/)
5. Install Git -- [link](https://git-scm.com/downloads)
6. Install Python 3 -- [link](https://www.python.org/downloads/)
7. Install Perl -- [link](https://www.activestate.com/products/perl/)
8. Clone the _IceSL Interface_ repository:
   1. `git clone https://github.com/icesl/icesl-interface`
9. Checkout out submodules:
   1. `cd icesl-interface`
   2. `git submodule update --init --recursive`
   3. `git submodule foreach git checkout master`
10. Run _CMake_ on the repo:
   1. Make a new folder for the build (e.g., `build/icesl-interface`)
   2. Either:
       - [Windows] run CMake-gui on the *icesl-interface* folder and choose the build folder created in the last step
       - Or execute:
          1. `cd build/icesl-interface`
          2. `cmake /src_dir/IceSL-interface` where `src_dir` is the folder where you cloned the repository.
11. Compile a sample plugin:
   - Either open the Visual Studio project produced by CMake and compile the `sampleInfillerPlugin` project.
   - Or execute in the icesl-interface build folder `make sampleInfillerPlugin`.
12. Place the resulting `sampleInfillerPlugin.dll` [Windows] or `sampleInfillerPlugin.so` [Linux] on the `icesl-plugins` folder contained in the IceSL assets directory (i.e., File &rarr; Open assets folder).
13. Open IceSL and select `SampleInfiller` as the infill type (remember that the option _Use Plugins_ needs to be activated).

![select_plugin](https://github.com/icesl/icesl-documentation/blob/main/plugin-system/infill_drop_down.png)

14. Slice and check if the resulting infill looks like the following image.

![sample_infill](https://github.com/icesl/icesl-documentation/blob/main/plugin-system/variable_width_result.png)

## Interface Specification <a name="specification"></a>

The plugin interface uses the namespace `IceSLInterface` and the base class for all plugins is `IPlugin`. A plugin **must not** derive from `IPlugin` under any circumstance. Appropriate derived classes for each type of plugin are provided and discussed further down.

We now expose the class `IPlugin` and the interface to manage (i.e., query or add) printing settings.

```c++
namespace IceSLInterface
{
class IPlugin
{
public:
  IPlugin() = default;
  virtual ~IPlugin() = default;

  // Initializes all resources (e.g., hardware handles, file assets, ports, etc) the plugin will use.
  // Returns `true` if successful
  virtual bool initialize(
    // `env` encapsulates the environment variables on which IceSL operates.
    // The class `IPluginEnvironment` is subject to change as the environment of IceSL changes.
    IPluginEnvironment &env 
  ) = 0;

  // Disposes of the resources used by the plugin.
  virtual void dispose() = 0;

  // Adds printing settings specific to the plugin to IceSL's settings panel.
  virtual bool addPluginSettings(
    // 'enumarable_settings' controls the printing settings of IceSL.
    // The `EnumerableSettingsInterface` class is the interface through which the user 
    // can query existing parameters or add new parameters specific to the plugin.
    // It is explained in detail on the next section.
    EnumerableSettingsInterface& enumerable_settings
  ) = 0;

  // Executes UI commands specific to the plugin.
  virtual void gui(
    // 'postService' is `true` whenever IceSL is done slicing the geometry and `false` otherwise.
    bool postService
  ) = 0;

  // These functions provide basic details of the plugin and are used by IceSL for UI purposes.
  virtual std::string name() const = 0;
  virtual std::string author() const = 0;
  virtual std::string comment() const = 0;
};
```

```c++
namespace IceSLInterface
{
class IPluginEnvironment
{
public:
  IPluginEnvironment() = default;
  virtual ~IPluginEnvironment() = default;

  // Set or gets the context of the UI library `ImGui` which is used by IceSL to
  // manage interface elements.
  void setImGuiContext(ImGuiContext* ctx);
  ImGuiContext* getImGuiContext() const;
  };
}
```

### Settings Interface <a name="settings"></a>

The interface of `EnumerableSettingsInterface` is the following:

```c++
namespace IceSLInterface
{
class EnumerableSettingsInterface
{
public:

  // Data type of setting
  enum e_Type { 
    e_Empty,            // No type
    e_Float,            // Decimal number
    e_Int,              // Integer number
    e_Bool,             // Boolean
    e_Text,             // String
    e_Select,           // Drop down list
    e_Ratios,           // N-channel ratio (e.g., [0.5,0.2,0,3])
    e_Field,            // 3D painted field
    e_Button,           // UI Button
    e_OverhangPointList // List of 3D points to support
  };

  // Data unit of setting
  enum e_Units {
    e_NoUnit,            // No unit
    e_MM,                // Millimeter
    e_CDegrees,          // Celsius degrees
    e_MMperSec,          // mm per second
    e_Percent,           // Percentage (0-100)
    e_Zoning,            // Field where values below 0.5 are false and otherwise true 
    e_Angle };           // Angle (in degrees)

  // Flags of setting
  enum e_Flags {
    e_NoFlag,            // No flags
    e_CanBePerLayer,     // Can have a per-layer value
    e_Internal,          // Never shown in interface
    e_CanBeField,        // Can have per 3D coordinate (i.e., field) value
    e_HasParameters      // Function triggered by setting has parameters
  };
  
  ...

```

A printing parameter in IceSL is represented by the nested class `SettingInterface`, its interface is fairly straightforward:

```c++

  ...

  class SettingInterface
  {
  public:
    
    // Queries whether the setting is constant (i.e., 'isConstantSetting') throughout the geometry
    // to be printed, or has a different value per printed layer (i.e., 'isPerLayerSetting')
    // or as a specific value based on 3D position (i.e., 'isFieldSetting')
    bool         isConstantSetting() const;
    virtual bool isPerLayerSetting() const = 0;
    virtual bool isFieldSetting()    const = 0;

    // Gets the setting's value into parameter `value`. The behavior is undefined if the setting's
    // type does not match the type of `value`.
    virtual void getValue(bool& value)        const = 0;
    virtual void getValue(int& value)         const = 0;
    virtual void getValue(float& value)       const = 0;
    virtual void getValue(std::string& value) const = 0;

    // Sets the setting's value to parameter `value`. The behavior is undefined if the setting's
    // type does not match the type of `value`.
    virtual void setValue(bool value)        = 0;
    virtual void setValue(int value)         = 0;
    virtual void setValue(float value)       = 0;
    virtual void setValue(std::string value) = 0;

    // Gets the type, units and flags of the setting.
    virtual e_Type  getType()  const = 0;
    virtual e_Units getUnits() const = 0;
    virtual e_Flags getFlags() const = 0;

    // Gets setting value at a certain height if `isPerLayerSetting()` returns `true`. Requires the 
    // setting to be of type `e_Float`.
    virtual double valueAtHeight(
      double h // height to query in millimeters w.r.t. bed level
    ) const = 0;

    // Gets setting value at a certain position if `isFieldSetting()` return `true`. Requires the 
    // setting to be of type `e_Float`.
    virtual double valueAtPosition(
      v3f pos // 3D position in millimeters w.r.t. field's lower-left-forward corner
     ) const = 0;
  };

  ...

```

Finally, to query or add a printing parameter, the interface is as follows:
  
```c++

  ...

  // Gets a setting by its internal name. For a complete list of internal names 
  // and their descriptions (English, Spanish and French) please refer to 
  // https://icesl.loria.fr/parameters/
  virtual std::unique_ptr<SettingInterface> getSettingByName(
    const std::string& internalName // setting's internal name
  ) const = 0;

  // Adds a setting specific to the plugin to IceSL's setting panel.
  template<typename T> std::unique_ptr<SettingInterface> addSettingFromPlugin(
    T* value, T* value_min, T* value_max, // Default minimum and maximum value respectively.
    const std::string& internalName, // Setting's internal name
    const std::string& displayName,  // Display (i.e., UI) name
    const std::string& group,        // Setting's group (e.g., slicing, supports, brush N, etc)
    const std::string& description,  // Setting's description tooltip
    int rank,                        // Order w.r.t. other settings (i.e., 0 = first)
    std::function<bool()> active_if = std::function<bool()>(), // visibility (i.e., shown) status
    e_Units units = e_NoUnit,        // Setting's unit
    e_Flags flags = e_NoFlag         // Setting's flags
  );

  // Same as 'addSettingFromPlugin' but the setting's type is a drop-down list selection
  virtual std::unique_ptr<SettingInterface> addSelectionFromPlugin(
    int* value,                        // Default value (index of element in 'selections')
    const std::string& internalName,   // Setting's internal name
    const std::vector<std::string>& selections, // Possible selections of drop-down list
    const std::string& displayName,    // Display (i.e., UI) name
    const std::string& group,          // Setting's group (e.g., slicing, supports, brush N, etc)
    const std::string& description,    // Setting's description tooltip
    int rank,                          // Order w.r.t. other settings (i.e., 0 = first)
    void(*selection_callback)(void*) = nullptr, // C-style callback function when selection changes
    void* userdata = nullptr,          // Parameter to callback
    std::function<bool()> active_if = std::function<bool()>(), // visibility (i.e., shown) status
    e_Units units = e_NoUnit,          // Setting's unit
    e_Flags flags = e_NoFlag           // Setting's flags
  ) = 0;

  // Gets the number of available brushes and printing extruders respectively.
  virtual int getNumberOfBrushes()   const;
  virtual int getNumberOfExtruders() const;
};
}
```

What follows are the interfaces of each type of plugin (post-processing contours, infill, post-processing and machine code). Each one has a separate _interface_ class for specific functions that are called by IceSL according to its function (e.g., an infill plugin must implement a function infilling a layer).

### Post-processing Contours Plugin <a name="post-processing-contours"></a>

A Post-processing Contours plugin gives the ability to modify the 2D contours resulting from the slicing output. 2D contours are represented by vectorized polygons. Derive from class `IPostProcessingContoursPlugin` when creating one.

```c++
namespace IceSLInterface
{
class IPostProcessingContoursPlugin : public IPlugin
{
public:
    
  IPostProcessingContoursPlugin() = default;
  ~IPostProcessingContoursPlugin() override = default;

  // Creates and returns a post-processing of contours interface
  virtual std::unique_ptr<IPostProcessingContoursInterface> createPostProcessingContours(const IceSLInterface::EnumerableSettingsInterface* settings) = 0;

  // Called by IceSL to save the internal name assigned to this plugin. Do not use.
  void setInternalName(const std::string& internal_name) { m_InternalName = internal_name; }

protected: 
  // Printing setting's internal name assigned by IceSL to this plugin
  std::string m_InternalName;
};
}
```

The interface for a post-processing contours plugins is specified as the following.

```c++
namespace IceSLInterface
{
class IPostProcessingContoursInterface
{
public:

  IPostProcessingContoursInterface(const EnumerableSettingsInterface* settings) : m_EnumerableSettings(settings) {}
  virtual ~IPostProcessingContoursInterface() = default;

  // Post-process all contours. This function is called by IceSL with the output of the slicer after the slicing process is done
  virtual bool postProcessContours(
    float contour_mm_per_int, // conversion factor between units used in contours to mm.
    std::vector<std::pair<double,double>>&
         layer_positions,    // heights (bottom and top) of each layer. <layer_0_bottom, layer_0_top>, ..., <layer_n_bottom,layer_n_top>
    std::vector<std::vector<std::pair<int, std::vector<v2i>>>>&
          _contours          // Contours as output by the slicer. Spec: <layer> x <contours> x <brush, outline>
                             //   An outline is defined a list of 2D points
                             //   A contour is defined as an outline and its associated brush
                             //   A layer is defined as a list of contours
                             //   A list of layers is the output of the slicer
                             //   
                             //   Modify the contents of this parameter with the post-processed contours 
  ) = 0;

protected:

  // Use this interface to access or add printing settings as well as query # of brushes or extruders (where applicable)
  const EnumerableSettingsInterface* m_EnumerableSettings;
  
};
}
```

### Infill Plugin <a name="infill"></a>

An infill plugin implements infill patterns that are applied for each resulting printing layer. Derive from class `IInfillerPlugin` when creating one.

```c++
namespace IceSLInterface
{
class IInfillerPlugin : public IPlugin
{
  public:

  IInfillerPlugin() = default;
  ~IInfillerPlugin() override = default;

  // Creates and returns an Infiller Interface
  virtual std::unique_ptr<IInfillerInterface> createInfiller() = 0;
}
```

The infiller interface is specified in class `IInfillerInterface`. All its functions must be implemented as they will be called by IceSL. Some of them serve the purpose of passing properties of the geometry to be printed to the plugin itself (e.g., `setNumSlices`).

```c++
namespace IceSLInterface
{
class IInfillerInterface
{
public:
  IInfillerInterface() = default;
  virtual ~IInfillerInterface() = default;

  // Sets the printing settings interface.
  void setSettings(const EnumerableSettingsInterface *settings) { m_EnumerableSettings = settings; }

  // Sets the total number of slices, before any infill is generated.
  virtual void setNumSlices(int num) = 0;

  // Sets the coordinate space information, before any deposition trajectory is generated
  // This allows to go to/from different spaces throughout the pipeline; for instance
  // to query per-layer or field parameters.
  virtual void setCoordSpaces(
    v3f processing_world_corner_mm, // corner of processing (slicing) space
    v3f processing_extent_mm,       // extent of processing (slicing) space
    v3f tight_world_corner_mm,      // corner of build (geometry) space
    v3f tight_extent_mm,            // extent of build (geometry) space
    v3f toolpaths_world_corner_mm,  // corner of toolpath (deposition trajectories) space
    v3f toolpaths_extent_mm         // extent of toolpath (deposition trajectories) space
  ) = 0;

  // Called when the infill plugin is about to be used for a brush, prior to infill generation.
  virtual void prepareInfill(int brush) = 0;

  // Called after the infill for a given brush has been generated.
  virtual void terminateInfill(int brush) = 0;

  // Called just before the path generation for a given layer
  virtual void prepareInfillForSlice(
    int id,                             // Layer number (0 means bottom layer)
    const AAB<2, int> &xy_slice_box,    // Layer position and dimension in world space
    float layer_height_mm,              // Layer height in millimeters w.r.t. bed level
    double layer_thickness_mm,          // Layer thickness in millimeters
    int brush                           // Brush of geometry to be infilled
  ) = 0;

  // Called on each surface within a layer. Returns 'true' if an infill was produced, 'false' to
  // default to IceSL's built-in infiller.
  virtual bool generateInfill(
    int    id,                  // Layer number (0 means bottom layer)
    float  layer_height_mm,     // Layer height in millimeters w.r.t. bed level
    double layer_thickness_mm,  // Layer thickness in millimeters
    int    brush,               // Brush of geometry to be infilled
    const ClipperLib::Paths &surface,            // Surface to infill
    std::vector<std::unique_ptr<IPath> > &fills, // Set this to the generated infill
    bool& preserve_order,       // Set to 'true' to preserve order of generated paths (defaults to false)
    ClipperLib::Paths &_fallback_surface         // Unfilled surfaces to be handled by IceSL (can be empty)
  ) = 0;

protected:

  // Use this interface to access or add printing settings as well as query
  // the number of brushes or extruders (where applicable)
  const EnumerableSettingsInterface* m_EnumerableSettings;
};
}
```

### Post-processing Plugin <a name="post-processing"></a>

A post-processing plugin can alter, reorder or add deposition trajectories that resulted from the slicing process. Altering a deposition trajectory is not possible, rather clone it, change it and replace it. Derive from class `IPostProcessingPlugin` when creating one.

```c++
namespace IceSLInterface
{
class IPostProcessingPlugin : public IPlugin
{
public:

  IPostProcessingPlugin() = default;
  ~IPostProcessingPlugin() override = default;

  // Creates and returns a Post-processing Interface
  virtual std::unique_ptr<IPostProcessingInterface> createPostProcessing(
    const IceSLInterface::EnumerableSettingsInterface* settings
  ) = 0;

  // Called by IceSL to save the internal name assigned to this plugin. Do not use.
  void setInternalName(const std::string& internal_name) { m_InternalName = internal_name; }

protected:
  // Printing setting's internal name assigned by IceSL to this plugin 
  std::string m_InternalName;
};
}
```

The interface for a post-processing plugin is rather simple.

```c++
namespace IceSLInterface
{
class IPostProcessingInterface
{
public:

  IPostProcessingInterface(const EnumerableSettingsInterface* settings) :
    EnumerableSettings(settings) 
  {}
  virtual ~IPostProcessingInterface() = default;

  // Post-process (per-extruder) the layer. This function is called by IceSL for each layer
  // (top to bottom) for each extruder that deposits material in that layer.
  //  Return 'true' if successful.
  virtual bool postProcessLayer(
    const int extruder,        // Extruder used in the layer being post-processed
    const int layerID,         // Layer number (0 means lowest layer)
    bool& spiral,              // 'true' if layer is to be spiralized. Value could be set by plugin
    const bool last_part,      // On few cases, IceSL separates in different parts an extruder's
                               // deposition paths in a layer (e.g., support structure).
                               // This boolean indicates if '_layers' is the last part of
                               // extruder 'extruder' in layer 'layerID'
    const v2i& start,          // Starting point of deposition paths in '_layer'
    float  layer_height_mm,    // Layer height in millimeters w.r.t. bed level
    double layer_thickness_mm, // Layer thickness in millimeters
    const std::vector<std::map<int, ClipperLib::Paths>>&
      contours_per_brush_per_slice, // Contours of each layer, mapped by its parent brush
    std::vector<std::shared_ptr<IceSLInterface::IPath>>&
      _layer                        // Deposition paths to post-process.
  ) = 0;

protected:

  // Use this interface to access or add printing settings as well as query
  // the number of brushes or extruders (where applicable)
  const EnumerableSettingsInterface* m_EnumerableSettings;
};
}
```

In function 'postProcessLayer', the parameter '_layer ' contains the deposition trajectories whereupon the plugin can post-process (recreate, remove, edit via cloning or add more deposition trajectories). It is worth mentioning that a post-processing plugin **should not** add traveling trajectories (i.e., trajectories without material deposition), IceSL takes care of this.

IceSL uses its own ordering algorithm on the resulting post processed trajectories. Thus, a post processing plugin should not concern itself over the printing order of the trajectories. Whatever order the trajectories are arranged in, IceSL will probably ignore.

### Machine Code Plugin <a name="machinecode"></a>

A Machine Code plugin has the ability to transform trajectories calculated by IceSL (deposition, traveling, etc) to machine instructions (e.g., G-Code). This makes possible targeting printing machines that do not conform to G-Code or other machine code Slice doesn't support.

```c++
namespace IceSLInterface
{
class IMachineCodePlugin : public IPlugin
{
public:

  IMachineCodePlugin() = default;
  ~IMachineCodePlugin() override = default;

  // Output file extension or "DIR" if outputting to a folder
  virtual std::string extension() const = 0;

  // Creates and returns an Machinde Code Interface
  IMachineCodeInterface interface virtual std::unique_ptr<IMachineCodeInterface> createMachineCode(
    std::unique_ptr<const ILayerSet>    layers,      // Layers resulting from the slicing process
    const EnumerableSettingsInterface*  settings,    // Interface to printing settings
    const std::set<int>&                used_brushes // Brushes used before slicing
   ) = 0;
};
}
```

```c++
namespace IceSLInterface
{
class IMachineCodeInterface
{
public:

  IMachineCodeInterface(
    std::unique_ptr<const ILayerSet>   layers,      // Layers resulting from the slicing process
    const EnumerableSettingsInterface* settings,    // Interface to printing settings
    const std::set<int>&               used_brushes // Brushes used before slicing
    ) : m_LayerSet(std::move(layers)), m_EnumerableSettings(settings)

  virtual ~IMachineCodeInterface() = default;

  // Called before Machine Code production starts.
  virtual bool startWriting(
    const std::string& filename // Output filename/directory
  ) = 0;

  // Perform Machine code production in incremental steps. Return 'false' when done and 'true' otherwise.
  virtual bool stepWriting() = 0;

  // Call when aborting the Machine Code production process (e.g., perform error handling).
  virtual void abortWriting() = 0;

  // Called to query the Machine Code production progress. Return value should be in the [0-1] interval.
  virtual float writingProgress() const = 0;

protected:
  // Layers resulting from the slicing process
  std::unique_ptr<const ILayerSet> m_LayerSet;

  // Use this interface to access or add printing settings as well as query
  // the number of brushes or extruders (where applicable)
  const EnumerableSettingsInterface* m_EnumerableSettings;
};
}
```

Intuitively, IceSL preemptively calls 'startWriting' before proceeding with 'stepWriting' until it signals it's done by returning 'false' all the while querying the progress by calling 'writingProgress'.

### Interface Structures <a name="structures"></a>

IceSL relies on data structures to pass information to plugins about deposition trajectories and sliced layers. There are three classes; `IPath`, `ILayer` and `ILayerSet`. In them we refer to _World Space_ as the space where geometry is constructed (e.g., CSG lua script). We also refer to _Build Space_ as the space where the geometry is printed (e.g., printing bed).

```c++
namespace IceSLInterface
{
class IPath
{
public:

  IPath() = default;
  virtual ~IPath() = default;

  // Returns 'true' if the path is cyclic (first point == last point).
  virtual bool isCyclic() const = 0;

  // Returns 'true' if the path comes from a plugin.
  virtual bool isCustom() const = 0;

  // Queries the extruder used for this path.
  virtual int getTool() const = 0;

  // Sets the extruder used for this path.
  virtual void setTool(int t) = 0;

  // Returns the path type bitfield. The output of this function is enumerated in file 
  // 'PathTypeBitField.h'
  virtual uint getPathType() const = 0;

  // Sets the path type bitfield for this path.
  virtual void setPathType(uint) = 0;

  // Initializes a path based on a trajectory. Must be called before any per-vertex
  // operation is performed.
  virtual void createPath(
    const ClipperLib::Path &path, // Path trajectory (vertices)
    bool cyclic                   // 'true' = open path, 'false' = closed path
  ) = 0;         

  // Adds an attribute to this path. Returns the attribute's index.
  virtual int  addPathAttribute(
    const std::string& pathAttribute // Path attribute name
  ) = 0;

  // Adds a per-vertex attribute to this path. Returns the new attribute index.
  virtual int  addPerVertexAttribute(
    const std::string& vertexAttribute // Vertex attribute name
  ) = 0;

  // Returns the number of vertices in the path (i.e., trajectory points).
  virtual int getNumVertices() const = 0;

  // Returns the position of the i-th vertex (i.e., trajectory point) from this path. 
  virtual ClipperLib::IntPoint getVertexPos(int) const = 0;

  // Gets all path attributes' names.
  virtual void getPathAttributes(
    std::vector<std::string>& _pathAttributes // Path attributes' names
  ) const = 0;

  // Returns the index of the path attributes, -1 if unknown.
  virtual int  getPathAttributeIndex(
    const std::string& pathAttribute // Path attribute's name
  ) const = 0;

  // Gets the value of the path attribute.
  virtual void getPathAttributeValue(
    int     pathAttribute,      // Path attribute index
    double& pathAttributeValue  // Path attribute value
  ) const = 0;

  // Sets the value of the path attribute.
  virtual void setPathAttributeValue(
   int    pathAttributeIndex,  // Path attribute index
   double pathAttributeValue   // Path attribute value
  ) = 0;

  // Gets all per-vertex attributes' names.
  virtual void getPerVertexAttributes(
    std::vector<std::string>& _vertexAttributes // Per-vertex attributes' names
  ) const = 0;

  // Returns the index of the per-vertex attribute, -1 if unknown.
  virtual int getPerVertexAttributeIndex(
    const std::string& vertexAtttribute // Per-vertex attribute's name
  ) const = 0;

  // Gets the value of the per-vertex attribute for the i-th vertex.
  virtual void getPerVertexAttributeValue(
    int     vertexAttributeIndex, // Per-vertex attribute index 
    int     vertexIndex,          // Vertex index
    double& vertexAttributeValue  // Per-vertex attribute value
  ) const = 0;

  // Sets the value of the per-vertex attribute for the i-th vertex.
  virtual void setPerVertexAttributeValue(
    int    vertexAttribute,       // Per-vertex attribute index 
    int    vertexIndex,           // Vertex index
    double vertexAttributeValue   // Per-vertex attribute value
  ) = 0;
};
}
```

Paths created by IceSL (e.g., when producing Machine Code) support the following attributes:
- Path attributes:
   * `"flow_multiplier"`
   * `"speed_multiplier"`
- Vertex attributes:
   * `"flow_multiplier"`
   * `"zoffset"`

As 'IPath' is a pure virtual class, it is sometimes necessary to have an implementation of it when constructing a path. For this purpose, the plugin interface provides the class 'Path'.

The `ILayer` and `ILayerSet` are specified next:

```c++
namespace IceSLInterface
{
class ILayer
{
public:

  ILayer() = default;
  virtual ~ILayer() = default;

  // Return the position of this layer top in build space.
  virtual double zTopBuildSpace() const = 0;

  // Returns the position of this layer top in world space.
  virtual double zTopWorldSpace() const = 0;

  // Returns the thickness of this layer (i.e., top - bottom) in millimeters.
  virtual double thickness() const = 0;

  // Returns the number of trajectories in this layer.
  virtual int  getNumPaths() const = 0;

  // Returns the i-th trajectory in this layer.
  virtual const IPath& getPath(
    int path_indx // Path index
  ) const = 0;

  // Gets/sets whether this layer is spiralized (no travel, continuous deposition).
  virtual bool isSpiral() const = 0;
  virtual bool& isSpiral() = 0;

  // Gets this layer attributes' names.
  virtual void getLayerAttributes(
   std::vector<std::string>& layerAttributes // Layer attributes' names
  ) const = 0;

  // Returns the index of the layer attribute, -1 if unknown.
  virtual int getLayerAttributeIndex(
    const std::string& layerAttribute
  ) const = 0;

  // Gets the value of the layer attribute.
  virtual void getLayerAttributeValue(
   int     layerAttributeIndex,
   double& layerAttributeValue
  ) const = 0;

  // Adds a trajectory to the end of this layer.
  virtual void addPath(
   const AutoPtr<IPath> path // Path to add
  ) = 0;
   
  // Inserts a trajectory in the j-th position of this layer.
  virtual void  insertPath(
   int j,                     // Index position to insert path
   const AutoPtr<IPath> path  // Path to insert
  ) = 0;

  // Replaces the trajectory in the j-th position of this layer.
  virtual void  replacePath(
    int j,                     // Index position of path to replace
    const AutoPtr<IPath> path  // Path to replace with
  ) = 0;

  // Removes the trajectory in the j-th position of this layer.
  virtual void removePath(
    int j // Index position of path to remove
  ) = 0;
};
}
```

```c++
namespace IceSLInterface
{
class ILayerSet
{
protected:
  ILayerSet() = default;

public:
  virtual ~ILayerSet() = default;

  // Returns the number of layers in this print.
  virtual int  getNumLayers() const = 0;

  // Returns the i-th layer of this print.
  virtual const ILayer& getLayer(
     int i // Layer index
  ) const = 0;
  virtual ILayer& getLayer(
    int i // Layer index
  ) = 0;

  // Converts trajectory coordinates (integer) to build space coordinates.
  virtual v2f xyBuildSpace(
    ClipperLib::IntPoint // Trajectory coordinates
  ) const = 0;

  // Converts trajectory coordinates (integer) to world space coordinates.
  virtual v2f xyWorldSpace(
    ClipperLib::IntPoint // Trajectory coordinates
  ) const = 0;
  };
}
```

## Creating Your Own Plugin <a name="creating"></a>

1. Decide what stage of the IceSL pipeline needs to be changed to achieve what you want to customize. Based on this selection choose the appropriate class.
2. Implement the shared library interface functions (discussed in the section below)
3. Derive from the appropriate plugin class and implement its methods:
```c++
class MyInfillerPlugin : public IceSLInterface::IInfillerPlugin
{
...
};
```
  - The `initialize` function usually goes like this:
```c++
bool initialize(IceSLInterface::IPluginEnvironment& env) override
{
  IInfillerPlugin::initialize(env);                 // Save the environment variables
  ImGui::SetCurrentContext(env.getImGuiContext());  // Set ImGui context (enables UI calls)
  gluxInit();                                       // Init OpenGL (enables OpenGL calls)
  return true;                                      // Success!
}
```
4. Derive from the appropriate interface class and implement its methods:
```c++
class MyInfillerInterface: public IceSLInterface::IInfillerInterface
{
...
};
```
- Given the class above, the `createInfiller` function from `IInfillerPlugin` becomes straightforward:
```c++
std::unique_ptr<IInfillerInterface> createInfiller () override
{
  return std::unique_ptr<IInfillerInterface>(new MyInfillerInterface());
}
```

### The Shared Library Interface <a name="sharedlibrary"></a>

Because plugins in IceSL are shared libraries, the Operating System require C-style functions to hook the main program (i.e., IceSL) to the shared library (i.e., the plugin). There are two functions that need to be implemented for this and their implementation is straightforward.

They need to be declared first thing...

```c++
extern "C" ICESL_PLUGIN_API IceSLInterface::IPlugin * createPlugin();
extern "C" ICESL_PLUGIN_API void destroyPlugin(IceSLInterface::IPlugin * plugin);
```

...and defined somewhere after.

```c++
IceSLInterface::IPlugin* createPlugin()
{
  return new MyInfillerPlugin();
}

void destroyPlugin(IceSLInterface::IPlugin* plugin)
{
  delete plugin;
}
```

### Plugin Examples <a name="examples"></a>

Sample plugins for each stage are include in the interface repository. We explain them here, however we do not include all code but rather point to the crucial parts together with some clarification.

#### `SamplePostProcessingContoursPlugin`

With this plugin the user can translate, scale and torsion (based on an angle and an axis of rotation) the contours produced by the slicing algorithm. The transformation can be per-layer, thus interpolating it w.r.t. height and it can also be specified per-brush.

```c++
bool SamplePostProcessingContoursPlugin::addPluginSettings(IceSLInterface::EnumerableSettingsInterface& enumerable_settings)
{
  // allocate memory for settings
  m_TorsionAngle.resize(enumerable_settings.getNumberOfBrushes(), 0);
  m_TorsionAxis.resize(enumerable_settings.getNumberOfBrushes(), v2f(0));
  m_ScaleFactor.resize(enumerable_settings.getNumberOfBrushes(), v2f(1));
  m_TranslateDistance.resize(enumerable_settings.getNumberOfBrushes(), v2f(0));
  // generate per-brush torsion angle setting
  for (unsigned int b = 0; b < m_TorsionAngle.size(); ++b) {

    // scale factor X
    std::unique_ptr<IceSLInterface::EnumerableSettingsInterface::SettingInterface> s0 =
      enumerable_settings.addSettingFromPlugin(
        &(m_ScaleFactor.at(b)[0]), &m_ScaleFactor_min, (float*)nullptr,
        std::string("scale_factor_x_") + std::to_string(b),
        std::string("Scale factor in X"),
        "Brush_" + std::to_string(b),
        "Scale factor in the X axis",
        1000,
        [this, &enumerable_settings]() -> bool {
          bool plugin_activated;
          enumerable_settings.getSettingByName(m_InternalName)->getValue(plugin_activated);
          return plugin_activated;
        },
        IceSLInterface::EnumerableSettingsInterface::e_NoUnit,
          IceSLInterface::EnumerableSettingsInterface::e_CanBePerLayer
          );
    if (s0 == nullptr) {
      return false;
    }
    // scale factor Y
    std::unique_ptr<IceSLInterface::EnumerableSettingsInterface::SettingInterface> s1 =
      enumerable_settings.addSettingFromPlugin(
        &(m_ScaleFactor.at(b)[1]), &m_ScaleFactor_min, (float*)nullptr,
        std::string("scale_factor_y_") + std::to_string(b),
        std::string("Scale factor in Y"),
        "Brush_" + std::to_string(b),
        "Scale factor in the Y axis",
        1001,
        [this, &enumerable_settings]() -> bool {
          bool plugin_activated;
          enumerable_settings.getSettingByName(m_InternalName)->getValue(plugin_activated);
          return plugin_activated;
        },
        IceSLInterface::EnumerableSettingsInterface::e_NoUnit,
          IceSLInterface::EnumerableSettingsInterface::e_CanBePerLayer
          );
    if (s1 == nullptr) {
      return false;
    }

    // torsion angle
    std::unique_ptr<IceSLInterface::EnumerableSettingsInterface::SettingInterface> s2 =
      enumerable_settings.addSettingFromPlugin(
        &m_TorsionAngle.at(b), &m_TorsionAngle_min, &m_TorsionAngle_max,
        std::string("torsion_angle_") + std::to_string(b),
        std::string("Torsion angle (degrees)"),
        "Brush_" + std::to_string(b),
        "Torsion angle in degrees",
        1002,
        [this, &enumerable_settings]() -> bool {
          bool plugin_activated;
          enumerable_settings.getSettingByName(m_InternalName)->getValue(plugin_activated);
          return plugin_activated;
        },
        IceSLInterface::EnumerableSettingsInterface::e_NoUnit,
        IceSLInterface::EnumerableSettingsInterface::e_CanBePerLayer
      );
    if (s2 == nullptr) {
      return false;
    }
    // torsion axis -- X component
    std::unique_ptr<IceSLInterface::EnumerableSettingsInterface::SettingInterface> s3 =
      enumerable_settings.addSettingFromPlugin(
        &(m_TorsionAxis.at(b)[0]), (float*)nullptr, (float*)nullptr,
        std::string("torsion_axis_x_") + std::to_string(b),
        std::string("Torsion axis X (mm)"),
        "Brush_" + std::to_string(b),
        "Torsion axis (mm) -- X component. Relative to center of geometry",
        1003,
        [this, &enumerable_settings]() -> bool {
          bool plugin_activated;
          enumerable_settings.getSettingByName(m_InternalName)->getValue(plugin_activated);
          return plugin_activated;
        },
        IceSLInterface::EnumerableSettingsInterface::e_NoUnit
      );
    if (s3 == nullptr) {
      return false;
    }
    // torsion axis -- Y component
    std::unique_ptr<IceSLInterface::EnumerableSettingsInterface::SettingInterface> s4 =
      enumerable_settings.addSettingFromPlugin(
        &(m_TorsionAxis.at(b)[1]), (float*)nullptr, (float*)nullptr,
        std::string("torsion_axis_y_") + std::to_string(b),
        std::string("Torsion axis Y (mm)"),
        "Brush_" + std::to_string(b),
        "Torsion axis (mm) -- Y component. Relative to center of geometry",
        1004,
        [this, &enumerable_settings]() -> bool {
          bool plugin_activated;
          enumerable_settings.getSettingByName(m_InternalName)->getValue(plugin_activated);
          return plugin_activated;
        },
        IceSLInterface::EnumerableSettingsInterface::e_NoUnit
      );
    if (s4 == nullptr) {
      return false;
    }
    
    // translation in X
    std::unique_ptr<IceSLInterface::EnumerableSettingsInterface::SettingInterface> s5 =
      enumerable_settings.addSettingFromPlugin(
        &(m_TranslateDistance.at(b)[0]), (float*)nullptr, (float*)nullptr,
        std::string("translate_distance_x_") + std::to_string(b),
        std::string("Translation distance in X (mm)"),
        "Brush_" + std::to_string(b),
        "Translation distance in the X axis in millimeters.",
        1005,
        [this, &enumerable_settings]() -> bool {
          bool plugin_activated;
          enumerable_settings.getSettingByName(m_InternalName)->getValue(plugin_activated);
          return plugin_activated;
        },
        IceSLInterface::EnumerableSettingsInterface::e_NoUnit,
        IceSLInterface::EnumerableSettingsInterface::e_CanBePerLayer
      );
    if (s5 == nullptr) {
      return false;
    }
    // translation in Y
    std::unique_ptr<IceSLInterface::EnumerableSettingsInterface::SettingInterface> s6 =
      enumerable_settings.addSettingFromPlugin(
        &(m_TranslateDistance.at(b)[1]), (float*)nullptr, (float*)nullptr,
        std::string("translate_distance_y_") + std::to_string(b),
        std::string("Translation distance in Y (mm)"),
        "Brush_" + std::to_string(b),
        "Translation distance in the Y axis in millimeters.",
        1006,
        [this, &enumerable_settings]() -> bool {
          bool plugin_activated;
          enumerable_settings.getSettingByName(m_InternalName)->getValue(plugin_activated);
          return plugin_activated;
        },
        IceSLInterface::EnumerableSettingsInterface::e_NoUnit,
        IceSLInterface::EnumerableSettingsInterface::e_CanBePerLayer
      );
    if (s6 == nullptr) {
      return false;
    }
    
  }
  return true;
}
```

The snippet above creates UI parameters for a 2D translation, scaling and a torsion angle together with a Z-oriented axis of rotation (specified as the 2D xy coordinate). Note the ```e_CanBePerLayer``` flag that allows setting the transformation _per-layer_.

```c++
bool SamplePostProcessingContours::postProcessContours(float contour_mm_per_int, std::vector<std::pair<double, double>>& layer_positions, std::vector<std::vector<std::pair<int, std::vector<v2i>>>>& _contours)
{
  // get layer thickness
  float layer_tickness_mm = 0.0f;
  // twist contours
  int layer = 0;
  // calculate contour center
  AAB<2> contour_box;
  for (auto& contours_layer : _contours) {
    for (auto& contour : contours_layer) {
      for (const auto& point_contour : contour.second) {
        contour_box.addPoint(v2f(static_cast<float>(point_contour[0]), static_cast<float>(point_contour[1])));
      }
    }
  }
  for (auto& contours_layer : _contours) {
    for (auto& contour : contours_layer) {
      // contour brush
      int brush_contour = contour.first;
      // get parameters at correct brush and height
      float xy_mm_per_int;
      m_EnumerableSettings->getSettingByName("xy_mm_per_int")->getValue(xy_mm_per_int);
      const auto& torsion_angle_setting = m_EnumerableSettings->getSettingByName("torsion_angle_"  + std::to_string(brush_contour));
      const auto& torsion_angle_axis_x  = m_EnumerableSettings->getSettingByName("torsion_axis_x_" + std::to_string(brush_contour));
      const auto& torsion_angle_axis_y  = m_EnumerableSettings->getSettingByName("torsion_axis_y_" + std::to_string(brush_contour));
      const auto& scale_factor_axis_x   = m_EnumerableSettings->getSettingByName("scale_factor_x_" + std::to_string(brush_contour));
      const auto& scale_factor_axis_y   = m_EnumerableSettings->getSettingByName("scale_factor_y_" + std::to_string(brush_contour));
      const auto& translate_distance_x  = m_EnumerableSettings->getSettingByName("translate_distance_x_" + std::to_string(brush_contour));
      const auto& translate_distance_y  = m_EnumerableSettings->getSettingByName("translate_distance_y_" + std::to_string(brush_contour));
      // torsion
      float axis_x, axis_y;
      torsion_angle_axis_x->getValue(axis_x);
      torsion_angle_axis_y->getValue(axis_y);
      v2f contours_center = contour_box.center() + v2f(axis_x / contour_mm_per_int, axis_y / contour_mm_per_int);
      float torsion_angle = 0.0f;
      if (torsion_angle_setting->isPerLayerSetting()) { // per-layer
        float layer_height = static_cast<float>(layer_positions.at(layer).first); // bottom height of layer
        torsion_angle = static_cast<float>(torsion_angle_setting->valueAtHeight(layer_height));
      } else { // constant 
        torsion_angle_setting->getValue(torsion_angle);
      }
      // scale
      float scale_x = 1.0f;
      if (scale_factor_axis_x->isPerLayerSetting()) { // per-layer
        float layer_height = static_cast<float>(layer_positions.at(layer).first); // bottom height of layer
        scale_x = static_cast<float>(scale_factor_axis_x->valueAtHeight(layer_height));
      } else { // constant 
        scale_factor_axis_x->getValue(scale_x);
      }
      float scale_y = 1.0f;
      if (scale_factor_axis_y->isPerLayerSetting()) { // per-layer
        float layer_height = static_cast<float>(layer_positions.at(layer).first); // bottom height of layer
        scale_y = static_cast<float>(scale_factor_axis_y->valueAtHeight(layer_height));
      } else { // constant 
        scale_factor_axis_y->getValue(scale_y);
      }
      // translate
      float translation_x = 0.0f;
      if (translate_distance_x->isPerLayerSetting()) { // per-layer
        float layer_height = static_cast<float>(layer_positions.at(layer).first); // bottom height of layer
        translation_x = static_cast<float>(translate_distance_x->valueAtHeight(layer_height));
      } else { // constant 
        translate_distance_x->getValue(translation_x);
      }
      translation_x /= xy_mm_per_int;
      float translation_y = 0.0f;
      if (translate_distance_y->isPerLayerSetting()) { // per-layer
        float layer_height = static_cast<float>(layer_positions.at(layer).first); // bottom height of layer
        translation_y = static_cast<float>(translate_distance_y->valueAtHeight(layer_height));
      } else { // constant 
        translate_distance_y->getValue(translation_y);
      }
      translation_y /= xy_mm_per_int;
      
      // transform points in contour
      std::vector<v2i> points_processed;
      for (const auto& point_contour : contour.second) {
        v2f point_pos(static_cast<float>(point_contour[0]), static_cast<float>(point_contour[1]));
        v2f point_centered               = point_pos - contours_center;
        v2f point_scaled                 = point_centered * v2f(scale_x, scale_y);
        v4f point_rotated                = LibSL::Math::quatf(v3f(0, 0, 1), static_cast<float>(M_PI) * torsion_angle / 180.0f) * v4f(point_scaled[0], point_scaled[1], 0.0f, 1.0f);
        v2f point_translated             = v2f(point_rotated[0], point_rotated[1]) + v2f(translation_x, translation_y);
        v2f point_transformed_uncentered = v2f(point_translated[0], point_translated[1]) + contours_center;
        points_processed.emplace_back(static_cast<int>(point_transformed_uncentered[0]), static_cast<int>(point_transformed_uncentered[1]));
      }
      contour.second = points_processed;
    }
    ++layer;
  }
  return true;
}
```

The function ```postProcessContours``` receives all contours as a reference-value parameter. This lets the plugin change each contour in-place. Contour coordinates throughout layers are relative, thus we first proceed to calculate the center of all geometry by going through each layer. We place the axis of torsion relative to the center (IceSL automatically centers geometry on the build plate). From here we proceed to rotate, scale and translate (according to the plugin's parameters' values) each contour in each layer and use this result to replace the unprocessed contour.

Note that contour coordinates are integer values that use a different coordinate system that is NOT the build space (e.g, each unit does not correspond to a mm or a cm). The transformation factor, from these integer units to millimeters is queried at the beginning of the function as parameter ```xy_mm_per_int```. It is important to be aware of this conversion factor because, for example, the translation parameters in X and Y created by the plugin are specified in millimeters and should be used with contour coordinates with the according conversion.

#### `SampleInfillerPlugin`

In this sample infiller plugin we attempt to create an infill pattern that densely fills the area with trajectories that are concentric to the area's perimeter.

```c++
bool SampleInfillerPlugin::addPluginSettings(IceSLInterface::EnumerableSettingsInterface& enumerable_settings)
{
  // Resizes vector to store all per-brush values of the setting
  m_LineWidth_mm.resize(enumerable_settings.getNumberOfBrushes(),0.4f);
  // Adds a 'Line Width' setting per-brush for this infiller
  for (int i = 0; i < (int)m_LineWidth_mm.size(); i++) {
    std::unique_ptr<IceSLInterface::EnumerableSettingsInterface::SettingInterface> s = 
    enumerable_settings.addSettingFromPlugin(
      &m_LineWidth_mm[i],   // Value storage
      &m_LineWidth_min_mm,  // Minimum value
      &m_LineWidth_max_mm,  // Maximum value
      // Setting's internal name appended with an 'i' index to differentiate each per-brush value
      "line_width_mm_" + std::to_string(i), 
      "Line width (mm)",    // UI Name
      "Brush_" + std::to_string(i), // Setting belongs to "Brush N" group
      // Setting's tooltip
      "Specifies the line width to be used during contouring. The flow is adjusted accordingly.",
      1000, // Rank. It's high so it appears last after IceSL's native settings
      // Show setting only when the sample infiller is selected on the 'Infill type' drown-down list
      [this, &enumerable_settings, i]() -> bool { 
        std::string infiller;
        enumerable_settings.getSettingByName("infill_type_" + std::to_string(i))->getValue(infiller);
        return infiller == this->name();
      }
    );
    if (s == nullptr) {
      return false;
    }
  }
  return true;
}
```

The code above adds a _Line Width_ setting for each possible brush used in the geometry. This width refers to the deposition width of the concentric trajectories of the infill, thus the thicker it is, the less concentric trajectories the infill creates.

```c++
bool SampleInfiller::generateInfill(
  int id, float height_mm, double thickness_mm, int brush,
  const ClipperLib::Paths& surface,
  std::vector<std::unique_ptr<IceSLInterface::IPath> >& fills,
  bool& preserve_order, ClipperLib::Paths& _fallback_surface)
{

  // Get extruder used for the infill by this brush
  int extruder_id = 0;
  {
    auto s = m_EnumerableSettings->getSettingByName("infill_extruder_" + std::to_string(brush));
    if (s == nullptr) {
      throw Fatal("This plugin is only for FDM");
    }
    s->getValue(extruder_id);
  }
  // Get extruder nozzle diameter
  float nozzle_diameter = 0.0f;
  {
    auto s = m_EnumerableSettings->getSettingByName("nozzle_diameter_mm_" + std::to_string(extruder_id));
    if (s == nullptr) {
      throw Fatal("This plugin is only for FDM");
    }
    s->getValue(nozzle_diameter);
  }
  // Get processing (i.e., slicing) scale factor
  float xy_mm_per_int = 0.0f;
  {
    auto s = m_EnumerableSettings->getSettingByName("xy_mm_per_int");
    if (s == nullptr) {
      throw Fatal("Missing setting");
    }
    s->getValue(xy_mm_per_int);
  }
  // Get line width (plugin's setting)
  float line_width_mm = 0.0f;
  {
    auto s = m_EnumerableSettings->getSettingByName("line_width_mm_" + std::to_string(brush));
    if (s == nullptr) {
      throw Fatal("Missing setting");
    }
    s->getValue(line_width_mm);
  }
  // Set fill percentage
  {
    auto s = m_EnumerableSettings->getSettingByName("infill_percentage_" + std::to_string(brush));
    if (s == nullptr) {
      throw Fatal("Missing setting");
    }
    s->setValue(100.0f);
  }
  // Generate infill
  float radius = line_width_mm / 2.0f;
  ClipperLib::Paths current = surface;
  while (true) {
    // Create concentric trajectory
    ClipperLib::ClipperOffset offseter;
    offseter.AddPaths(current, ClipperLib::jtMiter, ClipperLib::EndType::etClosedPolygon);
    ClipperLib::Paths contours;
    offseter.Execute(contours, - radius / xy_mm_per_int); // divided by `xy_mm_per_int` to be in processing space
    // Use line width as spacing
    radius = line_width_mm;
    // If there isn't more space for another concentric deposition path, stop
    if (contours.empty()) {
      break;
    }
    // Add infill trajectory to output vector
    ClipperLib::CleanPolygons(contours);
    for (const auto &cnt : contours) { // for all the contours that make up the concentric trajectory
      if (cnt.size() > 0) { // some paths may be empty after ClipperLib::CleanPolygons, these have to be skipped
        // insert contour as infill
        fills.push_back(std::unique_ptr<IceSLInterface::IPath>(new IceSLInterface::Path()));
        fills.back()->createPath(cnt, true);
        fills.back()->setPathType(PathType::e_Infill);
        // Set flow to be able to have the line width as the deposition width
        int flow_idx = fills.back()->addPathAttribute("flow_multiplier");
        fills.back()->setPathAttributeValue(flow_idx, line_width_mm / nozzle_diameter);
      }
    }
    // next
    current = contours;
  }
  return true;
}
```

Our `generateInfill` function queries the necessary printing settings and then loops for each concentric trajectory (created using the Clipper library) going inwards and creates the appropriate deposition paths. The loop stops when there's isn't more space for another concentric trajectory.

#### `SamplePostProcessingPlugin`

For our sample post-processing plugin we allow the user to change the deposition flow for the perimeters of the print specifically, something that isn't possible currently in IceSL.

```c++
bool SamplePostProcessingPlugin::addPluginSettings(IceSLInterface::EnumerableSettingsInterface& enumerable_settings)
{
  auto s = enumerable_settings.addSettingFromPlugin(
    // Value storage, minimum and maximum value
    &m_FlowMultiplierPerimeter, &m_FlowMultiplierPerimeter_min, &m_FlowMultiplierPerimeter_max,
    // Internal name, UI name and Group
    "flow_multiplier_perimeter", "Flow multiplier (perimeters)", "Processing",
    "Specifies a flow multiplier that only applies for perimeters.", // Tooltip
    1000, // Rank
    // Show only when plugin is selected
    [this, &enumerable_settings]() -> bool {
      bool plugin_activated;
      enumerable_settings.getSettingByName(m_InternalName)->getValue(plugin_activated);
      return plugin_activated;
    }
  );
  return s != nullptr;
```

We start by adding a _Perimeter Flow_ setting to IceSL's UI that is only visible/modifiable when the plugin is selected.

```c++
bool SamplePostProcessing::postProcessLayer(const int, const int, bool&, const bool, const v2i&, float, double, const std::vector<std::map<int, ClipperLib::Paths>>&, std::vector<std::shared_ptr<IceSLInterface::IPath>>& _layer)
{
  // Go through layer
  for (size_t i = 0; i < _layer.size(); i++) {
    if (_layer[i]->getPathType() & PathType::e_Perimeter) { // Post-process only perimeters
      // Clone path (IceSL created paths can't be modified)
      std::shared_ptr<IceSLInterface::IPath> path(new IceSLInterface::Path(*_layer[i]));
      // Get the flow multiplier index
      int attr_idx = path->getPathAttributeIndex("flow_multiplier"); 
      if (attr_idx < 0) {
        return false; // Flow multiplier should exist!
      }
      path->setPathAttributeValue(attr_idx, m_flow_multiplier_perimeter); // Set new flow
      _layer[i] = path; // Replace obsolete IceSL path with out new perimeter
    }
  }
  return true; // Success!
}
```

The function `postProcessLayer` goes through the whole layer specifically discerning perimeters. On each perimeter, its flow is changed with the one set by the user in the printing parameter added by the plugin.

#### `SampleMachineCodePlugin`

Finally, in the sample machine code plugin, we want to export a preview of each layer into an SVG file where each color stands for a specific type of trajectory. This is useful for debugging purposes when IceSL's path previewer isn't available or hard to discern. The sample plugin also shows these previews as UI elements, thus also exemplifying how to use the GUI functionality of plugins.

```c++
// Each layer gets an SVG file. Output to a directory
std::string extension() const override { return "DIR"; }
```

We opt for a folder output, thus the `extension` function returns `"DIR"`.

```c++
bool SampleMachineCodePlugin::addPluginSettings(IceSLInterface::EnumerableSettingsInterface& enumerable_settings)
{
  auto s = enumerable_settings.addSettingFromPlugin(
    &m_OutputTravel, static_cast<bool*>(nullptr), static_cast<bool*>(nullptr),
    "svg_machine_code_output_travel", "SVG show travel", "Slicing", "Draw travel lines in SVG output",
    2,
    [this, &enumerable_settings]() -> bool {
      std::string machine_code;
      enumerable_settings.getSettingByName("output_machine_code")->getValue(machine_code);
      return machine_code == this->name();
    }
  );
  return s != nullptr;
}
```

We add a plugin parameter that allows the user to add travel information to the SVG output. Note thar his parameter is of _boolean_ type, unlike the other sample plugins.

```c++
bool SampleMachineCode::startWriting(const std::string& filename)
{
  try {

    // Get appropriate layer subset
    bool layer_subset;
    m_EnumerableSettings->getSettingByName("save_layer_subset")->getValue(layer_subset);
    if (layer_subset) {
      m_EnumerableSettings->getSettingByName("first_layer_saved")->getValue(m_FirstLayer);
      m_EnumerableSettings->getSettingByName("number_layers_saved")->getValue(m_LastLayer);
      m_LastLayer += m_FirstLayer;
    }
    // Check bounds
    if (m_FirstLayer >= m_LayerSet->getNumLayers() || m_LastLayer > m_LayerSet->getNumLayers()) {
      throw Fatal("[SampleMachineCode::startWriting] Out of bounds!\n1st layer: %d\nLast layer: %d\nNo. of layers: %d\n", m_FirstLayer, m_LastLayer, m_LayerSet->getNumLayers());
    }

    // Calculate tightbox
    float nozzleDiameter;
    for (int l = m_FirstLayer; l < m_LastLayer; l++) {
      const IceSLInterface::ILayer& layer = m_LayerSet->getLayer(l);
      AAB<2> bsquare;
      for (int p = 0; p < layer.getNumPaths(); p++) {
        const IceSLInterface::IPath& path = layer.getPath(p);
        float nozzle;
        m_EnumerableSettings->getSettingByName("nozzle_diameter_mm_" + std::to_string(path.getTool()))->getValue(nozzle);
        nozzleDiameter = std::max(nozzle, nozzleDiameter);
        for (int v = 0; v < path.getNumVertices(); v++) {
          v2f point = m_LayerSet->xyBuildSpace(path.getVertexPos(v)); // build position
          point = v2f(LibSL::Math::quatf(v3f(1, 0, 0), (float)M_PI).toMatrix() * v4f(point[0], point[1], 0, 1)); // Rotate 180 in X to accommmodate for SVG coordinate system (Y is flipped)
          m_TightSquare.addPoint(point);
        }
      }
    }
    // Enlarge it so the perimeter trajectories are wholly visible an not only half (i.e., from the center)
    m_TightSquare.enlarge(nozzleDiameter / 2.0f);

    m_WritingLayer = m_FirstLayer;
    m_OutputDirectory = filename;
    m_EnumerableSettings->getSettingByName("svg_machine_code_output_travel")->getValue(m_OutputTravel);

    m_EnumerableSettings->getSettingByName("bed_size_x_mm")->getValue(m_BedSize[0]);
    m_EnumerableSettings->getSettingByName("bed_size_y_mm")->getValue(m_BedSize[1]);
   
  } catch (Fatal& f) {
    std::cerr << f.message() << std::endl;
    return false;
  }

  return true;
}
```

Function `startWriting` does basically three things. First, it fetches all printing parameters that are needed in the plugin code. Secondly, it calculates a bounding box of the printed geometry to pass to the SVG file as appropriate viewport dimensions (SVGs require this). Lastly, it fetches the bed size to be used as viewport dimensions for the GUI elements showing the preview.

```c++
bool SampleMachineCode::stepWriting()
{
  try {
    if (m_WritingLayer < m_LastLayer) { // for each layer
      // Output layer to SVG
      char filename[256];
      std::sprintf(filename, m_OuputFileFormat.c_str(), m_OutputDirectory.c_str(), m_WritingLayer);
      LibSL::SvgHelpers::Svg svg(filename, m_TightSquare, LibSL::Math::m4x4f::identity(), "mm");
      const IceSLInterface::ILayer& layer = m_LayerSet->getLayer(m_WritingLayer);
      bool spiral = layer.isSpiral();
      std::vector<const IceSLInterface::IPath*> travelPaths;
      for (int p = 0; p < layer.getNumPaths(); p++) { // for each trajectory in the layer
        const IceSLInterface::IPath& path = layer.getPath(p);
        std::string pathType = (spiral ? "Spiral" : pathTypetoStr(path.getPathType()));
        if (pathType == "Travel" || pathType == "Retract") {
          if (!m_OutputTravel) continue; // No travel output
          travelPaths.push_back(&path);
          continue;
        }
        float strokeWidth = 0;
        m_EnumerableSettings->getSettingByName("nozzle_diameter_mm_" + std::to_string(path.getTool()))->getValue(strokeWidth);
        v3f strokeColor = m_StrokeColors.at(pathType);
        svg.setProperties(toHexString(strokeColor), "none", strokeWidth);
        svg.startPath();
        for (int v = 0; v < path.getNumVertices(); v++) {
          v2f point = m_LayerSet->xyBuildSpace(path.getVertexPos(v)); // build position
          // Rotate 180 in X to accomodate for SVG coordinate system (Y is flipped)
          point = v2f(LibSL::Math::quatf(v3f(1, 0, 0), (float)M_PI).toMatrix() * v4f(point[0], point[1], 0, 1));
          svg.addPoint(point[0], point[1]);
        }
        svg.endPath(true);
      }
      // Travel paths drawn afterwards to make them visible
      for (const IceSLInterface::IPath* path : travelPaths)  {
        sl_assert(path != nullptr);
        v3f strokeColor = m_StrokeColors.at(pathTypetoStr(path->getPathType()));
        svg.setProperties(toHexString(strokeColor), "none", 0.05f);
        svg.startPath();
        for (int v = 0; v < path->getNumVertices(); v++) {
          v2f point = m_LayerSet->xyBuildSpace(path->getVertexPos(v)); // build position
          // Rotate 180 in X to accomodate for SVG coordinate system (Y is flipped)
          point = v2f(LibSL::Math::quatf(v3f(1, 0, 0), (float)M_PI).toMatrix() * v4f(point[0], point[1], 0, 1)); 
          svg.addPoint(point[0], point[1]);
        }
        svg.endPath(true);
      }

      // Prepare the OpenGL render target for this layer
      travelPaths.clear();
      GLint currentViewport[4];
      glGetIntegerv(GL_VIEWPORT, currentViewport); // save viewport
      m_SlicesRT.emplace_back(new RenderTarget2DRGBA(static_cast<uint>(m_BedSize[0]), static_cast<uint>(m_BedSize[1])));
      RenderTarget2DRGBA_Ptr RT = m_SlicesRT.back();
      RT->bind();
      glViewport(0, 0, RT->w(), RT->h());
      LibSL::GPUHelpers::clearScreen(LIBSL_COLOR_BUFFER | LIBSL_DEPTH_BUFFER, 1.0f, 1.0f, 1.0f, 1.0f);
      m_Shader->begin();
      m_Shader->t_matrix.set(m4x4f::identity());
      m_Shader->p_matrix.set(orthoMatrixGL(0.0f, m_BedSize[0], -m_BedSize[1], 0.0f, -1.0f, 1.0f));
      // Render the layer unto the render target
      for (int p = 0; p < layer.getNumPaths(); p++) {
        const IceSLInterface::IPath& path = layer.getPath(p);
        std::string pathType = (spiral ? "Spiral" : pathTypetoStr(path.getPathType()));
        if (pathType == "Travel" || pathType == "Retract") {
          if (!m_OutputTravel) continue; // No travel output
          travelPaths.push_back(&path);
          continue;
        }
        v3f strokeColor = m_StrokeColors.at(pathType);
        m_Shader->u_color.set(v4f(strokeColor, 1.0f));
        m_VAO->begin(GPUMESH_LINESTRIP);
        for (int v = 0; v < path.getNumVertices(); v++) {
          v2f point = m_LayerSet->xyBuildSpace(path.getVertexPos(v)); // build position
          // Rotate 180 in X to (Y is flipped)
          point = v2f(LibSL::Math::quatf(v3f(1, 0, 0), (float)M_PI).toMatrix() * v4f(point[0], point[1], 0, 1)); 
          m_VAO->vertex_3(point[0], point[1], 0.0f);
        }
        m_VAO->end();
        m_VAO->render();
      }
      //  Render the travel unto the render target
      for (const IceSLInterface::IPath* path : travelPaths) {
        v3f strokeColor = m_StrokeColors.at(pathTypetoStr(path->getPathType()));
        m_Shader->u_color.set(v4f(strokeColor, 1.0f));
        m_VAO->begin(GPUMESH_LINESTRIP);
        for (int v = 0; v < path->getNumVertices(); v++) {
          v2f point = m_LayerSet->xyBuildSpace(path->getVertexPos(v)); // build position
          // Rotate 180 in X to (Y is flipped)
          point = v2f(LibSL::Math::quatf(v3f(1, 0, 0), (float)M_PI).toMatrix() * v4f(point[0], point[1], 0, 1));
          m_VAO->vertex_3(point[0], point[1], 0.0f);
        }
        m_VAO->end();
        m_VAO->render();
      }
      // --
      m_Shader->end();
      RT->unbind();
      // Restore viewport
      glViewport(currentViewport[0], currentViewport[1], currentViewport[2], currentViewport[3]);
      // Next layer
      m_WritingLayer++;
    } else {
      // done
      m_DoneSlicesRT = true;
      return false;
    }
  } catch (Fatal& f) {
    std::cerr << Console::red << f.message() << Console::gray << std::endl;
    abortWriting();
    return false;
  }
  return true;
}
```

The machine code writing function above deals with two main tasks; creating the SVG and rendering the layer onto a texture for later use by a GUI window.

Creating the SVG is composed of creating the SVG file with the appropriate parameters (e.g., viewport, units), outputting all trajectories with their appropriate colors and outputting travel paths (if enabled by the user) lastly so their always visible (superimposed on other trajectories).

Rendering the layer on a texture uses _OpenGL_ and _LibSL_ functionality that is out of the scope of this documentation. In layman's terms, what it does is creating a texture in GPU memory, setting the correct viewport based on the bed size, rendering each trajectory transformed to build space with the appropriate color and restoring the viewport (IceSL uses OpenGL too, so it needs the viewport to be correct). Just as when creating the SVG file, travel trajectories are rendered last.

```c++
void SampleMachineCodePlugin::gui(bool)
{
  if (!m_ShowGui) { // will be true if window showing preview is closed!
    m_SlicesRT.clear(); // clean GPU resources
  }
  if (!m_SlicesRT.empty()) { // show rendered layers in ImGui subwindow
    static int shown_slice = 0;
    ImGui::SetNextWindowSize(ImVec2(0, 0));
    ImGui::SetNextWindowPos(ImVec2(ImGui::GetTextLineHeight(), ImGui::GetTextLineHeight() * 2), ImGuiCond_Once);
    ImGui::Begin("SampleMachineCodePlugin", &m_ShowGui);
    RenderTarget2DRGBA_Ptr SliceTex = m_SlicesRT.at(shown_slice);
    ImGui::Image(reinterpret_cast<ImTextureID>(static_cast<size_t>(SliceTex->texture())), ImVec2(static_cast<float>(SliceTex->w()), static_cast<float>(SliceTex->h())));
    ImGui::Separator();
    ImGui::SliderInt("Layer", &shown_slice, 0, static_cast<int>(m_SlicesRT.size()) - 1);
    ImGui::End();
  }
}
```

Finally, the ```gui``` function shows the rendered layers in a _ImGui_ window that has a slider to navigate all layers properly. Though _ImGui_ isn't explained here, its use is straightforward.