# **The Definitive Architecture and Engineering Guide to ST-Map and UV Remap Fuse Plugin Development for Blackmagic Design Fusion**

## **Fusion Fuse Plugin Development Architecture**

The development of custom processing nodes for Blackmagic Design Fusion encompasses multiple architectural pathways, ranging from simple XML-based macros to fully compiled OpenFX (OFX) C++ plugins. However, the Fuse Application Programming Interface (API) provides a highly efficient, text-based framework that bridges the gap between high-level node scripting and low-level plugin development.1 Fuses are authored in Lua and parsed by Fusion’s internal Just-In-Time (JIT) compiler upon application startup, allowing developers to create custom nodes with native graphical user interface (GUI) elements, multithreaded CPU processing, and OpenCL-driven GPU acceleration without the overhead of external build systems or platform-specific compilers.1

### **The Fuse API Reference: Registration and Initialization**

The lifecycle of a Fuse begins with its registration in the Fusion host environment. This mechanism is accomplished using the global FuRegisterClass() function, which defines the tool’s internal identity, category taxonomy, and default rendering capabilities.3 The function signature strictly requires an internal string name, a tool class constant, and a table of registry information commonly referred to as RegInfo.1

The standard registration pattern follows a precise dictionary structure to inform the host application of the plugin's operational parameters before instantiation.

Lua

FuRegisterClass("CustomSTMap", CT\_SourceTool, {  
    REGS\_Name \= "Custom ST-Map Remapper",  
    REGS\_Category \= "Transform\\\\Distort",  
    REGS\_OpIconString \= "STM",  
    REGS\_OpDescription \= "Applies absolute UV coordinate remapping via an external ST-Map",  
    REG\_NoMotionBlurCtrls \= true,  
    REG\_TimeVariant \= true,  
    REG\_Source\_GlobalCtrls \= true,  
})

The CT\_SourceTool constant is typically utilized for generators or tools that construct their own pixel data buffers from scratch, unlocking specific default controls such as output resolution and image depth.3 Conversely, CT\_Tool is utilized for standard image processing filters that require a primary, pre-existing input buffer to function.4

The RegInfo table accepts numerous configuration flags that alter the node's behavior within the Flow graph:

| Registry Flag | Data Type | Operational Description |
| :---- | :---- | :---- |
| REGS\_Name | String | The human-readable nomenclature displayed in the Fusion node graph and tool menus.3 |
| REGS\_Category | String | The hierarchical folder path determining where the tool resides within the application's Tools menu.3 |
| REGS\_OpIconString | String | A three-letter abbreviation utilized when searching for the tool via the quick-add dialog.3 |
| REG\_TimeVariant | Boolean | Forces the render engine to re-evaluate the node on every single frame, which is critical for operations dependent on time-based expressions or animated UV maps.3 |
| REG\_Source\_GlobalCtrls | Boolean | Injects the standard Image settings tab, allowing users to override the resolution, pixel aspect ratio, and bit depth of the output buffer.3 |
| REG\_NoMotionBlurCtrls | Boolean | Hides the default motion blur configuration tab, which is often unnecessary for strict per-pixel coordinate remapping tools.4 |

### **Defining Inputs and Control Widgets**

Input and output registration occurs within the Create() function. This operational block is invoked immediately when a user instantiates the node within the Flow graph.1 For an ST-Map plugin, the architecture fundamentally requires multiple image inputs—specifically, a primary image sequence (the background plate) and a secondary UV distortion map (the ST-Map).5

Inputs are declared into the node's internal state using the self:AddInput() method. The API provides a robust taxonomy of control widgets to expose parameters to the user in the Inspector panel, ranging from basic numerical sliders to complex spline arrays.1

To define a multiple-input node, secondary inputs must be explicitly declared and assigned a unique LINK\_Main priority index. This index dictates the hierarchical drawing order of the connection arrows on the node's visual representation within the user interface.1

Lua

function Create()  
    InImage \= self:AddInput("Source Image", "SourceImage", {  
        LINKID\_DataType \= "Image",  
        LINK\_Main \= 1,  
        INP\_Required \= true,  
    })  
      
    InSTMap \= self:AddInput("ST-Map Vector", "STMapVector", {  
        LINKID\_DataType \= "Image",  
        LINK\_Main \= 2,  
        INP\_Required \= true,  
    })  
      
    OutImage \= self:AddOutput("Output", "Output", {  
        LINKID\_DataType \= "Image",  
        LINK\_Main \= 1,  
    })

The data types supported by the Fuse API dictate the visual representation of the control in the Inspector. The LINKID\_DataType parameter defines the underlying variable type (e.g., Number, Point, Image), while the INPID\_InputControl parameter dictates the interactive widget.1

The declaration of standard UI widgets follows specific syntax patterns:

Lua

    \-- Slider Control  
    InMix \= self:AddInput("Distortion Mix", "DistortionMix", {  
        LINKID\_DataType \= "Number",  
        INPID\_InputControl \= "SliderControl",  
        INP\_Default \= 1.0,  
        INP\_MinScale \= 0.0,  
        INP\_MaxScale \= 1.0,  
    })

    \-- Checkbox Control  
    InInvertV \= self:AddInput("Invert V Axis", "InvertVAxis", {  
        LINKID\_DataType \= "Number",  
        INPID\_InputControl \= "CheckboxControl",  
        INP\_Integer \= true,  
        INP\_Default \= 0.0,  
    })

    \-- Combo Box (Dropdown) Control  
    InFilter \= self:AddInput("Interpolation Mode", "InterpolationMode", {  
        LINKID\_DataType \= "Number",  
        INPID\_InputControl \= "ComboControl",  
        INP\_Default \= 1.0,  
        INP\_Integer \= true,  
        { CCS\_AddString \= "Nearest Neighbor", },  
        { CCS\_AddString \= "Bilinear", },  
        { CCS\_AddString \= "Bicubic", },  
    })  
end

### **The Process Function and Image Data Structures**

The Process(req) function serves as the execution core of the Fuse plugin. It is invoked asynchronously by the Fusion render engine whenever downstream nodes or the viewport request a new evaluated frame.1 The req parameter passed into this function is the Request object. It contains the current temporal render context, including the absolute evaluation frame (req.Time), the proxy scale multiplier (req:IsQuick()), and specific metadata regarding motion blur sampling.1

Within the Process() block, the input image buffers and parameter states are extracted using the GetValue(req) method. Because network rendering or user interaction may result in missing inputs at any given frame, robust error handling is required to prevent segmentation faults or unhandled Lua exceptions during evaluation.8

Lua

function Process(req)  
    local img \= InImage:GetValue(req)  
    local stmap \= InSTMap:GetValue(req)  
    local mix\_val \= InMix:GetValue(req).Value  
    local invert\_v \= InInvertV:GetValue(req).Value  
      
    if img \== nil or stmap \== nil then return end  
      
    \-- Instantiate an empty output image matching the source attributes  
    local out \= Image({IMG\_Like \= img})  
      
    \-- Pixel processing logic executes here  
      
    \-- Publish the finalized buffer to the output stream  
    OutImage:Set(req, out)  
end

### **Domain of Definition (DoD) and Region of Interest (RoI) Operations**

High-performance image processing within node-based compositing environments relies heavily on the mathematical intersection of the Domain of Definition (DoD) and the Region of Interest (RoI). Understanding these concepts is strictly mandatory for developing efficient Fusion plugins.

The Domain of Definition represents the absolute bounding box of valid, non-transparent pixel data within an infinite mathematical plane. An image sequence may be explicitly formatted to a 4K resolution (3840x2160 pixels), but if only a small 200x200 pixel area in the upper quadrant contains non-zero data (such as a small tracked marker or a localized explosion element), the DoD is mathematically restricted to that specific 200x200 rectangular coordinate space.1 This optimization paradigm prevents the engine from calculating blank pixels.

Conversely, the Region of Interest dictates the subset of the image plane that the downstream nodes or the physical viewport are currently requesting to be evaluated.9 If a user zooms heavily into the lower-left quadrant of the viewer, the render engine sets the RoI exclusively to that quadrant. It propagates this RoI request upstream through the node graph, instructing all preceding operations to only compute the pixels necessary to satisfy that specific viewing frustum.

When a Fuse processes an image, the developer is responsible for respecting these geometric boundaries. The Request object provides methods to query these regions, and a properly engineered ST-Map Fuse must intersect the DoD of the input buffers with the requested RoI. However, ST-Maps introduce a complex spatial problem: a pixel located at coordinate ![][image1] in the destination image might require sampling a pixel from coordinate ![][image2] in the source image due to heavy distortion. Therefore, the source image's DoD must often be expanded or queried in its entirety, bypassing strict RoI limitations on the input fetch, to ensure that highly displaced pixels are successfully retrieved and not truncated by premature bounding box clipping operations.

### **Pixel Access API and Internal Memory Buffers**

The memory structure of a Fusion Image object supports multiple data formats, predominantly defaulting to 32-bit floating-point RGBA arrays (Float32) or 16-bit floating point (Float16) for high dynamic range compositing environments.10 Color data is maintained in linear RGB space, and the alpha matte channel is inherently coupled with the image buffer.1 Additionally, Fusion accommodates extended deep pixel channels, such as Z-Buffer depth, XYZ normals, and motion vectors within the same image object wrapper.1

In a pure Lua execution path, reading and writing individual pixels directly from the memory buffer via nested mathematical loops is architecturally permissible but generally discouraged due to the inherent performance degradation of interpreted per-pixel execution.11 The API does provide the Pixel() object for single-pixel instantiation and read operations, alongside ScanLine() and Image:Fill() for bulk row manipulations.12

To achieve a baseline level of multi-threaded CPU execution within Lua without resorting to C++, the Image:MultiProcessPixels() function is utilized.1 This function abstracts the threading model, dividing the target image into horizontal scanline bands and distributing the execution loop across the available hardware CPU cores.

Lua

out:MultiProcessPixels(nil, {src \= img, map \= stmap}, 0, 0, out.Width, out.Height,   
    function (x, y, p)  
        \-- CPU per-pixel execution loop  
        \-- Developers must manually fetch RGB coordinate values from the map image  
        \-- and manually interpolate the source image at the sub-pixel level  
    end  
)

A critical programmatic limitation arises when developing an ST-Map node purely in Lua. Fusion does not expose an optimized SamplePixel(x, y) function that natively handles bicubic or bilinear interpolation to the Lua scripting environment.5 When an ST-Map requests a pixel at a non-integer coordinate (e.g., ![][image3]), the developer writing a CPU-only Fuse must manually author the bilinear interpolation mathematics. This requires fetching the four nearest integer coordinates (450, 102), (451, 102), (450, 103), and (451, 103), extracting their RGBA values, and calculating the weighted average based on the fractional remainders (0.35, 0.89).5 This manual mathematical interpolation within an interpreted language creates severe execution bottlenecks.

### **Interpolation and Spatial Filtering Modes**

When sampling an image at arbitrary floating-point coordinates, the choice of spatial filtering dictates the visual fidelity of the resulting transformation. Available hardware-level interpolation modes in Fusion's internal C++ architecture include:

| Interpolation Filter | Mathematical Characteristic | Application Context |
| :---- | :---- | :---- |
| **Nearest Neighbor** | Snaps to the closest integer pixel coordinate.13 | Zero computational overhead; results in severe aliasing and staircasing. Used for technical data passes (e.g., Object IDs, Cryptomatte) where color blending would destroy data integrity. |
| **Linear (Bilinear)** | Calculates the weighted average of the 4 adjacent pixels.13 | Standard performance-to-quality ratio. Softens edges during heavy scaling. |
| **Cubic (Bicubic)** | Evaluates 16 adjacent pixels using a cubic spline function. | High visual fidelity. Preserves sharpness better than bilinear but can introduce ringing artifacts at high-contrast boundaries. |
| **Gaussian** | Applies a Gaussian distribution curve to the sample area.14 | Provides intense smoothing; highly resistant to aliasing but destroys high-frequency details. |
| **Sinc / Windowed Sinc** | Employs the sin(x)/x function across a broad pixel matrix.14 | Theoretically ideal reconstruction filter; highly computationally expensive. Retains maximum sharpness but exhibits noticeable ringing (Lanczos effect). |

As noted, while these filters are selectable within native nodes, developers cannot seamlessly invoke the higher-order filters (like Sinc or Gaussian) within a Lua MultiProcessPixels loop without authoring the complex convolution matrices from scratch. To access these optimized filtering modes efficiently, the processing pipeline must be transitioned to the GPU.

### **GPU Acceleration via OpenCL Implementation**

To achieve necessary real-time playback performance for an ST-Map plugin, the mathematical workload must be deferred to the Graphics Processing Unit (GPU). Fusion Fuses natively support embedded OpenCL C code, allowing developers to write high-performance, multithreaded kernels directly within the text of the .fuse file.3

The OpenCL source is defined as a multi-line Lua string block (encapsulated by \[\[... \]\]) and compiled dynamically at runtime by the host application.3 This JIT compilation strategy ensures cross-platform compatibility across distinct GPU vendors without requiring pre-compiled binary distributions.15

A profound architectural advantage of executing OpenCL inside a Fuse is the availability of Blackmagic's proprietary FuSampleImageCf() function.5 This specific API call allows the kernel developer to sample a Fusion image buffer at normalized floating-point coordinates, directly utilizing the GPU's hardware texture samplers to provide instantaneous, zero-cost linear or nearest-neighbor interpolation. This entirely circumvents the need to manually program bilinear filtering algorithms.

The implementation pattern requires passing the source image, the ST-Map image, and the empty output buffer from the host CPU memory to the GPU device memory:

Lua

local clsource \=\]

Within the Lua Process function, this kernel string is compiled, memory arguments are allocated, and the execution command is dispatched to the command queue:

Lua

\-- Compile the OpenCL string into a device-executable program  
local prog \= self.Comp:CompileOpenCL(clsource)

\-- Allocate OpenCL device memory for the output image buffer  
local outcl \= prog:CreateImage(out, "write")

\-- Instantiate the specific kernel function  
local kernel \= prog:CreateKernel("stmap\_warp")

\-- Bind the host memory buffers and variables to the kernel arguments  
prog:SetArg(kernel, 0, img)  
prog:SetArg(kernel, 1, stmap)  
prog:SetArg(kernel, 2, outcl)  
prog:SetArg(kernel, 3, img.Width, img.Height)  
prog:SetArgInt(kernel, 4, invert\_v)

\-- Dispatch the kernel to the GPU execution queue  
local success \= prog:RunKernel(kernel)  
if success then  
    \-- Retrieve the calculated buffer from device memory back to host memory  
    prog:Download(outcl, out)  
end

It is crucial to note that while OpenCL is natively integrated via the CompileOpenCL method, native NVIDIA CUDA kernels (.cu) cannot be dynamically compiled from a raw text string inside a .fuse file.16 If an explicit, proprietary CUDA architecture or specialized NVIDIA Tensor Core acceleration is fundamentally required for a project, the developer must abandon the Fuse API and utilize the compiled OpenFX (OFX) C++ Software Development Kit.17

### **Coordinate Systems: CPU vs. GPU Methodologies**

Understanding the underlying coordinate geometry in Fusion is paramount when developing sub-pixel distortion tools. Fusion operates strictly on a **bottom-left origin** (0,0) coordinate system.1 This is the standard Cartesian plane utilized in classical mathematics and OpenGL, but runs contrary to the top-left origin utilized by DirectX, HTML Canvas, and several competing compositing platforms.19

* **Pixel Coordinates (Absolute):** Measured as integers ranging from 0 to Width \- 1 on the X-axis, and 0 to Height \- 1 on the Y-axis. The extreme bottom-left pixel of the canvas is mathematically (0,0).1  
* **Normalized Coordinates (Relative):** Measured as floating-point decimals from 0.0 to 1.0 across both axes. The exact physical center of the image plane is strictly (0.5, 0.5), regardless of the underlying aspect ratio or absolute resolution.1

When processing image buffers in OpenCL, the structural coordinate requests diverge. The OpenCL function get\_global\_id(0) returns the absolute X pixel integer mapping directly to the physical thread block execution.21 However, the proprietary FuSampleImageCf() sampler strictly expects texture coordinates to be passed in normalized (0.0 to 1.0) space.5 This normalized expectation maps perfectly to the standardized mathematical definition of an ST-Map, eliminating the need for the kernel to manually divide the extracted red and green channel values by the absolute image dimensions before sampling.

### **Execution Performance and Tiling Behavior**

Fusion’s internal rendering engine is highly multi-threaded and relies heavily on complex directed acyclic graph (DAG) evaluations.22 When a node graph initiates a render, the Process() function of a Fuse is called exactly once per requested image frame.7 A common point of architectural confusion is whether Fusion executes the Process() function on a localized per-tile basis (similar to deeply partitioned rendering engines). It does not; the API passes the entirety of the requested region (as defined by the RoI intersection) into the Process() function as a single contiguous Request object. Internal multithreading is then handled explicitly by the developer utilizing API calls like MultiProcessPixels or by offloading the bulk matrix operations to the GPU via OpenCL.1

From a strict performance evaluation standpoint, the difference in pixel throughput between a Lua-based CPU loop and an OpenCL kernel is monumental. The overhead of the Lua interpreter managing garbage collection, dynamic typing, and memory pointers per-pixel creates a severe bottleneck. An operation executed via MultiProcessPixels across a 4K digital cinema plate (approximately 8.2 million pixels) performing manual bilinear interpolation can take several seconds to process a single frame. Conversely, an OpenCL kernel—which fuses operations into a localized execution command and offloads the data to the GPU's thousands of concurrent streaming multiprocessors—processes the identical 4K coordinate warp in under 5 milliseconds.5 In the GPU paradigm, the operational latency is limited almost entirely by the PCI-e bus memory transfer bandwidth required to push the image buffers between host RAM and device VRAM, rather than the mathematical computation itself.24

### **File Format, Deployment, and Pipeline Discovery**

Fuses are stored as uncompiled, plain text files utilizing a .fuse extension. Unlike compiled C++ OFX plugins which require separate binary builds for Windows, macOS, and Linux, a single .fuse file seamlessly encapsulates the entirety of the tool. This includes the Lua host logic, the UI widget definitions, the node parameter routing, and the OpenCL device kernel source code.1

Fusion dynamically discovers and compiles these files at application startup. The installation directories vary predictably by operating system 2:

* **macOS:** \~/Library/Application Support/Blackmagic Design/Fusion/Fuses/  
* **Windows:** C:\\Users\\\<User\>\\AppData\\Roaming\\Blackmagic Design\\Fusion\\Fuses\\ or universally at C:\\ProgramData\\Blackmagic Design\\Fusion\\Fuses\\  
* **Linux:** \~/.fusion/BlackmagicDesign/Fusion/Fuses/

Path mapping within the Fusion configuration architecture allows these physical OS directories to be referenced internally via the Fusion:\\Fuses or UserData:\\Fuses virtual paths, simplifying pipeline deployment across large network rendering clusters.26

## ---

**Existing ST-Map Solutions for Fusion**

### **Community Ecosystem: WeSuckLess Reactor**

The modern Fusion pipeline ecosystem relies heavily on "Reactor," a widely utilized, open-source package manager maintained by the WeSuckLess developer community.28 Reactor provides an automated deployment infrastructure for community-authored macros, Python scripts, and Lua Fuses.

Within the Reactor repository, there are several established solutions for ST-Map coordinate processing:

1. **ml\_stMap**: A hybrid macro/Fuse tool that performs standard UV remapping, heavily utilized for basic lens distortion workflows.30  
2. **STMapper**: An advanced, community-developed node specifically designed to handle high-fidelity coordinate displacement with specific accommodations for alpha channel preservation.32  
3. **Inverse STMap**: A specialized tool designed to reverse the mathematical operation, attempting to calculate the undistortion matrix grid iteratively from a previously distorted UV map.32

While these tools provide baseline functionality, certain legacy community implementations rely on nested arrays of native nodes or unoptimized CPU operations rather than streamlined OpenCL kernels. This can result in localized render latency or sub-optimal sub-pixel filtering during aggressive boundary transformations, driving the necessity for custom, facility-specific plugin development.

### **Fusion's Native Displace Node Mathematics**

A pervasive misconception among compositors migrating from competing software platforms is that Fusion's native Displace node can ingest and process an ST-Map directly. This is mathematically incorrect due to how the node parses its foreground data channels.

The Displace node explicitly expects **relative offsets** (delta vectors) rather than **absolute spatial coordinates**.34

* **ST-Map (Absolute Mapping):** A pixel value of R=0.2, G=0.8 explicitly dictates that the rendering engine should sample the source image at exactly 20% from the left boundary and 80% from the bottom boundary.  
* **Displace Node (Relative Mapping):** A pixel value of R=0.2, G=0.8 dictates that the rendering engine should shift its *current* spatial sample lookup by a delta offset (e.g., subtracting or adding a spatial distance). This offset is then multiplied by a user-defined "Refraction Strength" slider scalar.34

The underlying displacement formula utilized by the native node is essentially:

X\_new \= X\_current \+ (Map\_Red \- 0.5) \* Scale\_Factor

To force the native Displace node to temporarily act as an ST-Map warper, a technical director must author a macro that generates a mathematically perfect normalized identity gradient, subtracts that gradient from the incoming ST-Map to convert the absolute coordinates into relative delta offsets, and then feeds the result into the Displace node. This workflow is highly computationally wasteful and degrades floating-point precision, resulting in image softening.

### **The Custom Tool Node Evaluation**

The Custom Tool node serves as Fusion’s visual scripting powerhouse, allowing artists and technical directors to author per-pixel mathematical expressions natively within the node graph without deploying external code files.35 It accepts up to three image inputs (c1, c2, c3) and exposes internal variables for the normalized horizontal and vertical coordinates (x, y).35

An ad-hoc ST-Map operation can be achieved within a Custom Tool by routing the source image to Image 1 and the ST-Map coordinate render to Image 2\. In the specific Channel tabs (Red, Green, Blue), the developer writes an expression to lookup the pixel data of c1 based on the Red and Green spatial coordinates provided by c2.

The expression language provides access to standard geometric functions, including:

| Mathematical Operators | Expression Syntax | Operational Output |
| :---- | :---- | :---- |
| **Trigonometry** | sin(n), cos(n) | Returns trigonometric values for oscillatory displacement.37 |
| **Min / Max** | min(x,y), max(x,y) | Clamps bounds, evaluating the highest or lowest of the variables.35 |
| **Distance** | dist(x1,y1,x2,y2) | Calculates the spatial distance vector between two Cartesian points.35 |
| **Conditionals** | iif(condition, true\_val, false\_val) | Inline boolean evaluation, preventing complex nested logic.38 |

Despite its immense flexibility, the Custom Tool node suffers from severe performance degradation. It parses and compiles the textual mathematical expressions into CPU instructions that are executed iteratively per-pixel, completely lacking the benefit of GPU thread-block parallelization or OpenCL vectorization.38 While it is an excellent environment for prototyping algorithms, it cannot sustain real-time playback for modern 4K or 8K digital cinema pipelines, making the development of a dedicated OpenCL Fuse the mandatory architectural choice for production deployment.

## ---

**ST-Map Technical Reference**

### **Mathematical Definition and Coordinate Encoding**

An ST-Map (frequently referred to as a UV map in 3D rendering and shading pipelines) is a rasterized image representation of a complex 2D spatial transformation.39 Instead of representing visual color, it encodes the precise destination coordinates of a pixel lookup operation directly into the red, green, and blue spectral channels of the image data.

The standard industry mathematical encoding dictates:

* **Red Channel (S or U axis):** Represents the horizontal ![][image4] spatial coordinate.  
* **Green Channel (T or V axis):** Represents the vertical ![][image5] spatial coordinate.  
* **Blue Channel:** Usually ignored in 2D transformations, frequently set to a constant 0.0 or 1.0 depending on the generating application's pipeline requirements.39

The normalization convention for an ST-Map strictly maps the absolute integer boundaries of the image definition to a 0.0 to 1.0 floating-point range.

![][image6]  
![][image7]  
Where ![][image8] represents the absolute spatial coordinate of the pixel. A perfect, undistorted "identity" ST-Map manifests visually as a smooth, multi-hued gradient where the bottom-left corner evaluates to absolute black \[0.0, 0.0, 0.0\] and the top-right corner evaluates to solid yellow \[1.0, 1.0, 0.0\].39

### **Coordinate Conventions: Divergence Across Post-Production Platforms**

The most pervasive technical friction when exchanging ST-Maps across multiple post-production applications is the fundamental divergence in coordinate system axis orientations.

| Application | Origin (0,0) Location | V-Axis / Y-Axis Direction | Native ST-Map Compatibility |
| :---- | :---- | :---- | :---- |
| **Foundry Nuke** | Bottom-Left | Points Upwards (+Y is up) | Native / Default 39 |
| **BMD Fusion** | Bottom-Left | Points Upwards (+Y is up) | Native / Default 1 |
| **Adobe After Effects** | Top-Left | Points Downwards (+Y is down) | Inverted V-Axis required 41 |
| **Autodesk Flame** | Bottom-Left | Configurable (defaults to Bottom-Left) | Native / Configurable via STMap Node 43 |

Because Adobe After Effects utilizes an inverted Cartesian plane where the Y-axis positively increases as it moves downwards from the top-left corner, an ST-Map generated in Nuke or Fusion will appear vertically mirrored (flipped upside-down) when applied inside After Effects.41 A robust, production-ready Fuse plugin must explicitly expose an Invert V Axis checkbox widget within its UI to instantly calculate the inverse matrix ![][image9] before passing the mapped coordinates to the OpenCL image sampler, thereby ensuring cross-pipeline compatibility.

### **Matchmoving Software Export Formatting**

Dedicated matchmoving, camera tracking, and photogrammetry applications (such as Science.D.Visions 3DEqualizer, The Pixel Farm PFTrack, and Andersson Technologies SynthEyes) rely heavily on ST-Maps. They utilize this format to export highly complex, non-linear lens distortion topographies into a baked raster format that a 2D compositor can easily utilize without requiring access to the proprietary lens calculation models natively housed inside the tracking software.44

**Data Requirements:**

1. **File Format:** OpenEXR (.exr), providing lossless data compression.  
2. **Bit Depth:** 32-bit floating-point (Float32).  
3. **Data Range:** Pixel coordinate values will frequently dip below 0.0 and exceed 1.0 to accommodate heavy overscan stretching.

*Precision Loss Pitfall:* A fatal pipeline error is exporting or rendering ST-Maps in 16-bit Half-Float (Float16) or standard 8-bit integer formats. An 8-bit image only provides 256 discrete mathematical coordinate steps. If applied to a 4K image (3840 pixels wide), multiple adjacent source pixels will be forced to round to the exact same coordinate value, causing severe "stepping," "staircasing," or jagged blocky distortion artifacts. Utilizing 32-bit float is absolutely mandatory to ensure infinite sub-pixel coordinate precision.46

### **The Baking of Lens Distortion Models**

When a matchmoving application mathematically generates an ST-Map, it is systematically baking a complex non-linear algebraic model into a rasterized coordinate grid. The most ubiquitous optical model utilized in VFX tracking is the **Brown-Conrady model**, which algorithmically accounts for both radial distortion (barrel and pincushion warping) and tangential distortion (decentering alignment errors due to imperfectly manufactured lens elements).48

The Brown-Conrady formulation maps a mathematically perfect, undistorted physical point ![][image10] to a visually distorted point ![][image11] via a localized polynomial expansion:

![][image12]  
![][image13]  
Where:

* ![][image14] dictates the optical center of distortion on the sensor plane.  
* ![][image15] calculates the radial distance from the optical center.  
* ![][image16] represents the radial distortion coefficients.  
* ![][image17] represents the tangential distortion coefficients.50

By generating a uniform grid and passing every single pixel coordinate through this algorithm, the matchmoving software writes the resulting ![][image10] vector output directly into the Red and Green channels of the EXR file. This methodology completely detaches the heavy, repetitive algebraic computation from the compositing software's render loop, transferring the geometric complexity into a simple 2D texture lookup operation.50

### **Antialiasing and Overscan Pitfalls**

A critical geometric pitfall in ST-Map deployment occurs at the outer boundaries of the image raster. Because ST-Maps rely on continuous sub-pixel sampling, any antialiasing, motion blur, or Gaussian filtering applied to the ST-Map image itself will mathematically blend the extreme edge coordinate (e.g., 1.0) with the exterior background canvas color (usually absolute black, 0.0). This creates a mathematically invalid, averaged coordinate value (e.g., 0.5), causing the pixels at the absolute edge of the frame to abruptly snap or smear heavily toward the center of the image space.51

To mitigate this catastrophic artifact, an ST-Map must never be pre-multiplied with an alpha channel, and edge filtering or blurring must be strictly avoided during generation. Furthermore, because removing heavy barrel distortion geometrically expands the image data outward, the ST-Map must be generated with significant **overscan** (rendering an area physically larger than the final delivery resolution) to ensure that pixels pushing beyond the normalized 0.0 to 1.0 boundary are preserved and not destructively cropped by the Domain of Definition bounding box.46

## ---

**Fusion Scripting & Plugin Ecosystem**

### **The LuaJIT Environment and Standard Libraries**

The Blackmagic Fusion execution environment utilizes Lua as its primary scripting backbone, specifically deploying the highly optimized **LuaJIT 2.1** (Just-In-Time compiler) framework.4 LuaJIT offers drastically superior performance compared to standard interpreted Lua because it traces internal execution paths during runtime and actively compiles heavily utilized algorithmic code branches directly into machine-level assembly instructions.54

Within a standard Fuse, developers are granted access to a robust subset of standard Lua libraries. The math, string, and table libraries are fully available, integrated, and highly optimized for immediate use. However, the os and io libraries (which govern operating system calls and raw filesystem access) are historically restricted, partially disabled, or sandboxed in certain network-rendering contexts. This security restriction prevents malicious scripts from arbitrarily modifying the filesystem across a rendering farm, though they generally operate normally during standard interactive use in desktop Fusion Studio deployments.6

### **Calling External C Libraries via Lua FFI**

One of the most potent architectural capabilities of the LuaJIT environment is the native inclusion of the Foreign Function Interface (FFI) library. The FFI layer allows a standard Lua script to declare plain C data structures and directly invoke external compiled C/C++ binaries (.dll, .so, or .dylib files) without the necessity of writing complex, intermediary boilerplate binding code utilizing the traditional Lua C-API.54

This functionality allows a Fuse developer to escape the mathematical speed limitations of Lua and tap directly into heavy, proprietary C++ computer vision libraries (such as OpenCV, localized machine learning tensor networks, or custom proprietary studio lens solvers).

The standard syntax pattern for utilizing FFI within a Fuse requires loading the dynamic library into memory and explicitly mapping the C-declarations:

Lua

local ffi \= require("ffi")

\-- Declare the absolute C function signatures using standard C syntax  
ffi.cdef\[\[  
    void process\_stmap\_data(float\* r\_channel, float\* g\_channel, int width, int height);  
\]\]

\-- Load the external dynamic library from the filesystem  
local mylib \= ffi.load("my\_custom\_vfx\_lib")

function Process(req)  
    \-- Convert Fusion Image buffer data to raw C-pointers  
    \--...  
      
    \-- Pass the pointers directly to the external C++ library for processing  
    mylib.process\_stmap\_data(red\_ptr, green\_ptr, img.Width, img.Height)  
end

By utilizing the FFI integration, developers can maintain the rapid, text-based iteration speed and ease-of-deployment of a .fuse file while seamlessly outsourcing mathematically heavy, proprietary matrix calculations to pre-compiled, highly optimized binary modules.54

### **Architectural Differences: Fuses vs. Macros vs. Groups vs. OFX**

Understanding when to deploy a Fuse requires understanding its operational placement within the broader Fusion extensibility architecture.6

| Extensibility Architecture | Native Language | Execution Backend | Performance Profile | Distribution & Deployment |
| :---- | :---- | :---- | :---- | :---- |
| **Group Operator** | UI-based | Native Nodes | Native Speed | Saved as a .comp snippet; highly volatile and prone to accidental user modification. |
| **Macro** | XML / Lua | Native Nodes | Native Speed | Stored as plain text; locks parameters to prevent accidental modification, but often creates immense UI clutter with grouped parameters.8 |
| **Fuse** | Lua / OpenCL | JIT CPU / OpenCL GPU | Extremely Fast | Single .fuse text file; dropped into a system directory. Compiles on-the-fly, bridging the gap between script and plugin.1 |
| **OpenFX (OFX)** | C++ | Native CPU / CUDA / OpenCL | Maximum Speed | Requires external C++ compilation per OS architecture; robust but requires complex build systems and installers to deploy.2 |

Macros are excellent for combining an array of existing nodes (such as a predetermined sequence of transforms, blurs, and merges) into a single, cohesive tool. However, because they inherently rely on chaining existing tools, they cannot invent fundamentally new mathematical pixel operations without leaning heavily on the exceptionally slow Custom Tool node.8

Fuses serve as the perfect architectural middle-ground for a custom ST-Map tool. Because complex sub-pixel UV remapping requires per-pixel mathematical evaluation not natively exposed by a dedicated standalone Fusion tool, a Fuse allows the developer to inject custom OpenCL code to execute the lookup matrix directly on the GPU. This achieves the rendering performance profile of a compiled OFX C++ plugin but radically retains the distribution simplicity of a plain text Macro.1

Tiling and multithreading behavior within this ecosystem is rigorously managed by the host. As established, the Process function is evaluated per-image request.7 If developers require granular block-level tiling execution—where operations are specifically staggered across discrete spatial tiles—they must either rely on the internal MultiProcessPixels scanline dispatcher, or carefully construct their OpenCL thread block dimensions to optimize L1 cache hits and shared memory bandwidth across the GPU matrix.1 By marrying the rapid prototyping of Lua with the sheer parallelized power of OpenCL, the Fuse API provides an optimal environment for deploying production-grade spatial distortion tools.

#### **Works cited**

1. Fusion SDK \- Blackmagic Design, accessed on March 25, 2026, [https://documents.blackmagicdesign.com/UserManuals/Fusion\_Fuse\_SDK.pdf?\_v=1687158010000](https://documents.blackmagicdesign.com/UserManuals/Fusion_Fuse_SDK.pdf?_v=1687158010000)  
2. What is a .fuse file? : r/davinciresolve \- Reddit, accessed on March 25, 2026, [https://www.reddit.com/r/davinciresolve/comments/1qrzh3r/what\_is\_a\_fuse\_file/](https://www.reddit.com/r/davinciresolve/comments/1qrzh3r/what_is_a_fuse_file/)  
3. OpenCL Fuses: Fuse Template and Structure \- Bryan Ray — visual effects \-, accessed on March 25, 2026, [https://bryanray.name/2017/07/21/opencl-fuses-fuse-template-and-structure/](https://bryanray.name/2017/07/21/opencl-fuses-fuse-template-and-structure/)  
4. User Manual \- Fusion 9 \- Blackmagic Design, accessed on March 25, 2026, [https://documents.blackmagicdesign.com/UserManuals/Fusion9\_Manual.pdf](https://documents.blackmagicdesign.com/UserManuals/Fusion9_Manual.pdf)  
5. OpenCL Fuses: Patterns \- Bryan Ray — visual effects \-, accessed on March 25, 2026, [https://bryanray.name/2017/08/31/opencl-fuses-patterns/](https://bryanray.name/2017/08/31/opencl-fuses-patterns/)  
6. SCRIPTING GUIDE AND REFERENCE MANUAL February 2016 \- Blackmagic Design, accessed on March 25, 2026, [https://documents.blackmagicdesign.com/UserManuals/Fusion8\_Scripting\_Guide.pdf](https://documents.blackmagicdesign.com/UserManuals/Fusion8_Scripting_Guide.pdf)  
7. Atoms/com.AndrewHazelden.LifeSaver/Fuses/IO/LifeSaver.fuse · master · We Suck Less / Reactor · GitLab, accessed on March 25, 2026, [https://gitlab.com/WeSuckLess/Reactor/blob/master/Atoms/com.AndrewHazelden.LifeSaver/Fuses/IO/LifeSaver.fuse](https://gitlab.com/WeSuckLess/Reactor/blob/master/Atoms/com.AndrewHazelden.LifeSaver/Fuses/IO/LifeSaver.fuse)  
8. Voronoi Fuse — Developer's Diary \- Bryan Ray — visual effects \-, accessed on March 25, 2026, [http://bryanray.name/2017/05/17/voronoi-fuse-developers-diary/](http://bryanray.name/2017/05/17/voronoi-fuse-developers-diary/)  
9. Fusion \- Blackmagic Design, accessed on March 25, 2026, [https://documents.blackmagicdesign.com/UserManuals/Fusion17\_Manual.pdf](https://documents.blackmagicdesign.com/UserManuals/Fusion17_Manual.pdf)  
10. Tool Reference Manual \- Fusion 9 \- Blackmagic Design, accessed on March 25, 2026, [https://documents.blackmagicdesign.com/UserManuals/Fusion9\_Tool\_Reference.pdf](https://documents.blackmagicdesign.com/UserManuals/Fusion9_Tool_Reference.pdf)  
11. Best way to access pixel in OpenGL? \- Stack Overflow, accessed on March 25, 2026, [https://stackoverflow.com/questions/456376/best-way-to-access-pixel-in-opengl](https://stackoverflow.com/questions/456376/best-way-to-access-pixel-in-opengl)  
12. Simple example of drawing lines and polygons in Blackmagic Fusion .fuse (lua) · GitHub, accessed on March 25, 2026, [https://gist.github.com/cambiata/0b1f6cb281271971966ce30d48acb908](https://gist.github.com/cambiata/0b1f6cb281271971966ce30d48acb908)  
13. Image Resampling — ImFusion Suite documentation, accessed on March 25, 2026, [https://docs.imfusion.com/suite/Base/Algorithms/Base.ImageResampling.html](https://docs.imfusion.com/suite/Base/Algorithms/Base.ImageResampling.html)  
14. What's the relation between Cycles' sampling pattern and the pixel filter?, accessed on March 25, 2026, [https://blender.stackexchange.com/questions/58867/whats-the-relation-between-cycles-sampling-pattern-and-the-pixel-filter](https://blender.stackexchange.com/questions/58867/whats-the-relation-between-cycles-sampling-pattern-and-the-pixel-filter)  
15. The Fused Kernel Library: A C++ API to Develop Highly-Efficient GPU Libraries \- arXiv, accessed on March 25, 2026, [https://arxiv.org/html/2508.07071v1](https://arxiv.org/html/2508.07071v1)  
16. How to run OpenCL Kernel (khronos example)? \- c++ \- Stack Overflow, accessed on March 25, 2026, [https://stackoverflow.com/questions/73771250/how-to-run-opencl-kernel-khronos-example](https://stackoverflow.com/questions/73771250/how-to-run-opencl-kernel-khronos-example)  
17. CUDA \+ user scripting (e.g. Lua) \- NVIDIA Developer Forums, accessed on March 25, 2026, [https://forums.developer.nvidia.com/t/cuda-user-scripting-e-g-lua/19606](https://forums.developer.nvidia.com/t/cuda-user-scripting-e-g-lua/19606)  
18. Automatic Horizontal Fusion for GPU Kernels \- Department of Computer Science, University of Toronto, accessed on March 25, 2026, [http://www.cs.toronto.edu/\~fanl/papers/hfuse-cgo22.pdf](http://www.cs.toronto.edu/~fanl/papers/hfuse-cgo22.pdf)  
19. Specific reasons why a top left origin is better/worse than a bottom left origin for computer graphics \- Software Engineering Stack Exchange, accessed on March 25, 2026, [https://softwareengineering.stackexchange.com/questions/252386/specific-reasons-why-a-top-left-origin-is-better-worse-than-a-bottom-left-origin](https://softwareengineering.stackexchange.com/questions/252386/specific-reasons-why-a-top-left-origin-is-better-worse-than-a-bottom-left-origin)  
20. How can I use a coordinate system where the top left of my window is 0,0 : r/opengl \- Reddit, accessed on March 25, 2026, [https://www.reddit.com/r/opengl/comments/a7cvuh/how\_can\_i\_use\_a\_coordinate\_system\_where\_the\_top/](https://www.reddit.com/r/opengl/comments/a7cvuh/how_can_i_use_a_coordinate_system_where_the_top/)  
21. All Things GPU: Part 2\. Intro to CUDA and OpenCL | by John Boero | HashiCorp Solutions Engineering Blog | Medium, accessed on March 25, 2026, [https://medium.com/hashicorp-engineering/all-things-gpu-part-2-4ac1c30a20ed](https://medium.com/hashicorp-engineering/all-things-gpu-part-2-4ac1c30a20ed)  
22. Solved: Multithreading \- Autodesk Forums, accessed on March 25, 2026, [https://forums.autodesk.com/t5/fusion-support-forum/multithreading/td-p/12257789](https://forums.autodesk.com/t5/fusion-support-forum/multithreading/td-p/12257789)  
23. Recursive tree traversal dependence analysis \- Purdue e-Pubs, accessed on March 25, 2026, [https://docs.lib.purdue.edu/cgi/viewcontent.cgi?article=1648\&context=open\_access\_theses](https://docs.lib.purdue.edu/cgi/viewcontent.cgi?article=1648&context=open_access_theses)  
24. CUDA Kernel Fusion Strategies \- Emergent Mind, accessed on March 25, 2026, [https://www.emergentmind.com/topics/cuda-kernel-fusion](https://www.emergentmind.com/topics/cuda-kernel-fusion)  
25. CUDA How Does Kernel Fusion Improve Performance on Memory Bound Applications on the GPU? \- Stack Overflow, accessed on March 25, 2026, [https://stackoverflow.com/questions/53305830/cuda-how-does-kernel-fusion-improve-performance-on-memory-bound-applications-on](https://stackoverflow.com/questions/53305830/cuda-how-does-kernel-fusion-improve-performance-on-memory-bound-applications-on)  
26. Fuses \[Fus\], accessed on March 25, 2026, [https://www.steakunderwater.com/VFXPedia/\_\_man/Resolve18-6/DaVinciResolve18\_Manual\_files/part2342.htm](https://www.steakunderwater.com/VFXPedia/__man/Resolve18-6/DaVinciResolve18_Manual_files/part2342.htm)  
27. Path Maps, accessed on March 25, 2026, [https://www.steakunderwater.com/VFXPedia/\_\_man/Resolve18-6/DaVinciResolve18\_Manual\_files/part1874.htm](https://www.steakunderwater.com/VFXPedia/__man/Resolve18-6/DaVinciResolve18_Manual_files/part1874.htm)  
28. Docs/Installing-Reactor.md · master · We Suck Less / Reactor \- GitLab, accessed on March 25, 2026, [https://gitlab.com/WeSuckLess/Reactor/-/blob/master/Docs/Installing-Reactor.md](https://gitlab.com/WeSuckLess/Reactor/-/blob/master/Docs/Installing-Reactor.md)  
29. Docs/Using-Reactor.md · master · We Suck Less / Reactor \- GitLab, accessed on March 25, 2026, [https://gitlab.com/WeSuckLess/Reactor/-/blob/master/Docs/Using-Reactor.md](https://gitlab.com/WeSuckLess/Reactor/-/blob/master/Docs/Using-Reactor.md)  
30. pftrack 2026 to fusion stmap workflow \- YouTube, accessed on March 25, 2026, [https://www.youtube.com/watch?v=FPPIhbAzhBU](https://www.youtube.com/watch?v=FPPIhbAzhBU)  
31. stMap for Blackmagic Fusion \- YouTube, accessed on March 25, 2026, [https://www.youtube.com/watch?v=xcPMCSikobw](https://www.youtube.com/watch?v=xcPMCSikobw)  
32. Reactor Package Manager, accessed on March 25, 2026, [https://kartaverse.github.io/Reactor-Docs/](https://kartaverse.github.io/Reactor-Docs/)  
33. Someone could create for me a STmap? : r/NukeVFX \- Reddit, accessed on March 25, 2026, [https://www.reddit.com/r/NukeVFX/comments/rb6nak/someone\_could\_create\_for\_me\_a\_stmap/](https://www.reddit.com/r/NukeVFX/comments/rb6nak/someone_could_create_for_me_a_stmap/)  
34. Displace Node in Fusion \- JayAreTV, accessed on March 25, 2026, [https://jayaretv.com/fusion/displace-node/](https://jayaretv.com/fusion/displace-node/)  
35. Custom Tool \[CT\] \- We Suck Less, accessed on March 25, 2026, [https://www.steakunderwater.com/VFXPedia/\_\_man/Resolve18-6/DaVinciResolve18\_Manual\_files/part2406.htm](https://www.steakunderwater.com/VFXPedia/__man/Resolve18-6/DaVinciResolve18_Manual_files/part2406.htm)  
36. Custom Tool Node \- JayAreTV, accessed on March 25, 2026, [https://jayaretv.com/fusion/custom-tool-node/](https://jayaretv.com/fusion/custom-tool-node/)  
37. Blackmagic Fusion Simple Expressions-Cookbook \+ Tutorial \- Page 5 of 5 \- Noah Hähnel, accessed on March 25, 2026, [https://noahhaehnel.com/blog/fusion-simple-expressions-cookbook/5/](https://noahhaehnel.com/blog/fusion-simple-expressions-cookbook/5/)  
38. Blackmagic Fusion Simple Expressions-Cookbook \+ Tutorial \- Page 2 of 5 \- Noah Hähnel, accessed on March 25, 2026, [https://noahhaehnel.com/blog/fusion-simple-expressions-cookbook/2/](https://noahhaehnel.com/blog/fusion-simple-expressions-cookbook/2/)  
39. Blog | Demystifying ST Maps \- Ben McEwan, accessed on March 25, 2026, [https://benmcewan.com/blog/demystifying-st-maps](https://benmcewan.com/blog/demystifying-st-maps)  
40. Q100448: How to create a custom STMap image in Nuke \- Foundry Support, accessed on March 25, 2026, [https://support.foundry.com/hc/en-us/articles/360000184919-Q100448-How-to-create-a-custom-STMap-image-in-Nuke](https://support.foundry.com/hc/en-us/articles/360000184919-Q100448-How-to-create-a-custom-STMap-image-in-Nuke)  
41. How Space Works in Adobe After Effects (for Beginners) \- PremiumBeat, accessed on March 25, 2026, [https://www.premiumbeat.com/blog/how-space-works-in-adobe-after-effects/](https://www.premiumbeat.com/blog/how-space-works-in-adobe-after-effects/)  
42. Use 3D layers in After Effects \- Adobe Help Center, accessed on March 25, 2026, [https://helpx.adobe.com/after-effects/using/3d-layers.html](https://helpx.adobe.com/after-effects/using/3d-layers.html)  
43. Autodesk Flame Family 2024 Help | Position Menu Settings, accessed on March 25, 2026, [https://help.autodesk.com/view/FLAME/2024/ENU/?guid=GUID-2E4CCEDD-6CD8-4C55-B239-09E3BC425898](https://help.autodesk.com/view/FLAME/2024/ENU/?guid=GUID-2E4CCEDD-6CD8-4C55-B239-09E3BC425898)  
44. Using STMap based deformations for Lens Distortion workflow \- VFX Rants, accessed on March 25, 2026, [http://vfx-rants.blogspot.com/2013/07/using-stmap-based-deformations-for-lens.html](http://vfx-rants.blogspot.com/2013/07/using-stmap-based-deformations-for-lens.html)  
45. SynthEyes \- Production Grade 3D Tracking and Camera Solving | Boris FX, accessed on March 25, 2026, [https://borisfx.com/products/syntheyes/](https://borisfx.com/products/syntheyes/)  
46. ST Maps for undistort \- Page 2 \- Logik Forums, accessed on March 25, 2026, [https://forum.logik.tv/t/st-maps-for-undistort/1664?page=2](https://forum.logik.tv/t/st-maps-for-undistort/1664?page=2)  
47. Saving Stabilization Maps in SynthEyes \- YouTube, accessed on March 25, 2026, [https://www.youtube.com/watch?v=4jRNJEmun8I](https://www.youtube.com/watch?v=4jRNJEmun8I)  
48. Tangram Vision Blog | The Innovative Brown-Conrady Model, accessed on March 25, 2026, [https://www.tangramvision.com/blog/the-innovative-brown-conrady-model](https://www.tangramvision.com/blog/the-innovative-brown-conrady-model)  
49. Distortion (optics) \- Wikipedia, accessed on March 25, 2026, [https://en.wikipedia.org/wiki/Distortion\_(optics)](https://en.wikipedia.org/wiki/Distortion_\(optics\))  
50. Brown's Distortion Model & How To Use It \- Foamcoreprint.com, accessed on March 25, 2026, [https://www.foamcoreprint.com/blog/what-are-calibration-targets](https://www.foamcoreprint.com/blog/what-are-calibration-targets)  
51. stmap bad edge pixels \- Foundry Community, accessed on March 25, 2026, [https://community.foundry.com/discuss/topic/98218/stmap-bad-edge-pixels](https://community.foundry.com/discuss/topic/98218/stmap-bad-edge-pixels)  
52. Trackers\! 3Dequalizer question about undistort resolutions. : r/vfx \- Reddit, accessed on March 25, 2026, [https://www.reddit.com/r/vfx/comments/c33sgd/trackers\_3dequalizer\_question\_about\_undistort/](https://www.reddit.com/r/vfx/comments/c33sgd/trackers_3dequalizer_question_about_undistort/)  
53. Running LuaJIT, accessed on March 25, 2026, [https://luajit.org/running.html](https://luajit.org/running.html)  
54. FFI Library \- LuaJIT, accessed on March 25, 2026, [https://luajit.org/ext\_ffi.html](https://luajit.org/ext_ffi.html)  
55. Lua API Reference \- Frame \- Brilliant Documentation, accessed on March 25, 2026, [https://docs.brilliant.xyz/frame/frame-sdk-lua/](https://docs.brilliant.xyz/frame/frame-sdk-lua/)  
56. Where and when load a library in luajit ffi \- Stack Overflow, accessed on March 25, 2026, [https://stackoverflow.com/questions/16447456/where-and-when-load-a-library-in-luajit-ffi](https://stackoverflow.com/questions/16447456/where-and-when-load-a-library-in-luajit-ffi)

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACsAAAAXCAYAAACS5bYWAAACG0lEQVR4Xu2WPWtVQRCGX43GpLBQKwtNkTJ1VIKNRNTCykaLwCVFIJ1FIIqtFhKwsdDCNP4BURsRtRIUBEEURLATki6J+QBR8WPezF3Z+96d4zlBbhofmGKfmbNn755l9gL/6S2nVPSIgxY7VVYxbXFZZQ/5pSLikMWiyjY3LL5ZLFkcl1wT5uEL+mRxWHKk3+KnyhKcZEClsWpxLRt/sbiejevCReRHjO87k40TL+CbEzJm8VWlMY7uT7O/4P7GVXQ/c7bgSB/K/g/fUT6r/PSlB+kmVFbA+vcq4Z7HT6E/qTLB5KBKuOcPUejfqqyA9U9Vwv1NlcYHi1cqyV6Ud4/Qr6mEe57durD+oUq4f6TSuIJgTScQJOB+WSXcR88o7J2svacJuP+o0riAYP5JBAm4/6wS7mu1mDasv68S7p+rNI4iWFMLQQLuS10i2pEI1j9WCfd3VBqjCNZ0DEEC7ks5utsqK2B91A3Oq4S70nuxD0HCuIXu3I622505dpKL2VjhQnWeIwWXYBuNcpsJXnUlmBvJxmwp2iHSF+ACSqSLJL8h1y1eZ+OcdxZvVCY40YzKNkPw/DP4nb7Qmd7kHNzf1UQGmzzneWCxYvGyM90B606rTMxabKhsCPv1JZVbIB2zSliwS2UDqna1CU9QvtU64D+gJu0o5wDK12lTeIH8UBkxZzGlsgZ7VGyR2gtNtFT0iGH8ux+9vfwGSKmGtjgRW4cAAAAASUVORK5CYII=>

[image2]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGUAAAAXCAYAAAASloEFAAAEhUlEQVR4Xu2YW+hnUxTHFzOMS5jBhITyoDwME2XQNMVIkgfkVtI/aTSlpNEMZvBgFA15kDwMeUFI7iGXpCRyqSEzTJPkEiYa437LZX/OXut31ln2+Z3z+/d/+P/y+9Tqt9d377PO+e2zL2sfkQkTJkyf06MwYcaYVt+uTHZtFCfMGLsn+z6Kwzgs2ZdRVF5O9k+yH5NNhTrjlGQfSW73YKjz3Cu5zWfJDg91Rt9YXXAtMX5NdnOo8zwqud2WZHuFOuOGZD8k+yXZZaHO2DvZi5JjvZ1sl2Z1xTnJ3o1iGwTaI4qJ35PN0fI+UneoZ1Wyv53PjKNdhDZ+CtPmDOdD31hdcM2BWj5W/b/q6ordVLfBwf/EP2TQIsPLesn5HyR73flwqORr91T/APV3HbSoQT8oipGTJXd+5EbJARglBn7sJPyjC9qtzl+vmuesgtYnVhfXJNskzQ5ZLTnOHU57LdkXzofbpflM+wbfQJvv/J+TPeJ8eCfZb0EDZhqzdyh/SnkvWST55nSeEV/K2cE3eMlep8yIi6CzdELfWF28Kbn9XUGPz075bucDA9S34eWW7o3GUuz9C5wPa1Uv0aYPoIFNuy5oy95ivKJa5BP5bwewN0XQ79Ry31hdsC88Js2ZMk9yDItjS9X1gxaZI1Q/V31/jcfry7S8tK6umFJ9/6AD+plRNGyf6GI/yZkDG51np5Sv3yxNnfLTzjfQn9dy31jT4TrJMa5Qf7H67GGehaqzBILvfI/Xr9LycXV1xfmqLwk6/JHshSgaZDqlm3rYUzZKXgfjdG976Pek1hmxlB+vqwegb3PlrljThet3OP9U1a50GixQ/R71257J6zdp+Zi6uoJMC/3ioAPZ5adRNC6V8k3biA9JGl26ngzF65SfdL6BzoYLfWONCi/926AdJTkmo9xDxoZOYgLx/xpev1zLzD7PeaovDzqwOpTiVkzJkMoCz0hu/5D6bfvAx9LUKZemK7qNyr6xRoGzCstfhDMEMVnWPCQd6Da6fed7vG57ykl1dcUlqpMuR56VctyKE6W9ksyDA5OHjZH2ZGywTv1IzJgot2VfF2q5b6y+sDRxmPPEZ4rLsWVfdlYhqSndG+1DLVsSMUr2xbV+OW1ga2gJdMyfch9Q7WGn4ccMA41ZZfBC4n1OKGh9YgFnqGEweu+PojRnDYfU950Pa6T5THR0fEZAOz74lkUaz6legvNLHDANuJDvMpHPk20Imr0oz9eS01bjYMltODEbdDSa/2rAKIyfHPrEekI1/nQJO12X7BbXjhQ2/hf82LlofFkwblPNU5oV+JZaR6jjXNYKDa6OomKZz1b9pdNKsJFul3p0HNmsrjhNct1Tyb5L9kazekBXLF7wN1pXgo3dXkK0uO7bzOA0Tpp6X7O6gjMcbd6S3B+M8tJ3LfZZPuXwS/uYRHjann0AD/ZTFMeAkb64ziIuSvZVFEvw5uZGcRZDSlvK/8cB+ppluRO+1tohbhzwX5LHCQ7rr0ZxGGzqK6I4Symt6bMdvmzwNXlkpqIwYcYY1+X2/82/amh/8asdvJEAAAAASUVORK5CYII=>

[image3]: <data:image/png;base64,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>

[image4]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAXCAYAAAAGAx/kAAAAp0lEQVR4XmNgGAWkgmgg/gnE/5HwGyT5X2hyt5HksAI3BojCp2ji3ED8D4i50MTxApit6GIkg5UMEI3NUD6IzYyQJh4wMiBc9Q2IBVClSQO/GSAG2aNLkApOMkAMuocuQQqYBcTlDNgDnWjwF4hZoWxnBohBdxDSxIHPQCyKJkayq54AsQm6IAMiKdSgSyCDFgbUpP8SVZphLZIcCJ8D4kIUFaNgpAMAXYMxGjJZzX0AAAAASUVORK5CYII=>

[image5]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAXCAYAAAAC9s/ZAAAAmElEQVR4XmNgGAUgsAyIfwDxfyR8E0UFAwMjkhwIf0GVhoADDBDJGjRxGJgBxJvRBZGBEAPCBnRgB8Rn0QWxAWwGgAz+jCaGEyxigBgwEUkM3UC8gIUB1RX/gJgZIU0cgBnwHohl0eSIAv0MEAPC0CWIBdgCkiQA0vwBXZBYoM8AMaAEXYIQiAHiIwwI54NccABZwSgY1gAAzGwoiimZM7IAAAAASUVORK5CYII=>

[image6]: <data:image/png;base64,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>

[image7]: <data:image/png;base64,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>

[image8]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAC0AAAAYCAYAAABurXSEAAACHElEQVR4Xu2Vz0sVURTHTxphgZC5EEIXLWwTRLSQaOGPFiGCBEIrF4+oQFpJkVqL/oAgUhCNNuHKRQtBJMq9QbRwJaIhoouwWkhQgUQ/zvfNve+d95258+YVOC78wJe553vO3LnD/SVySL5cZWOfucBGNYZUY2zmwB82QrSpPrKZE2dUu2wmgb9rYDNHvqv62bRcVu2xmTPtUmWZ/JSDsZYZDPoEmx4kj7Np6FM9V5108XXVjKq+VJGN86pZVRP5R6XctwXjeswmaJT0acDaalYdk6juteqKqsvFWcE7TyT5PcQb5IFFCSzbHol34plTnTMx6j6b9i+Tq4b/xgvT9iC+Qx54JvHaIjckkFAeUoy6W65d69Lodk/0sWb8i847YjzPqATGVpBAguiQbHVpYFOhDzt7C85L4r4EcpckkCDeSLa6NCYk3gfi0EUyLfH6ItjJiQmJ1u+Wa6Pmk8mdlvgx+YhiZlXi30J8lzwPNv0PNj14EacDA39Kygf9JuUs2LTwXpFvmZTK9965uM54FuTG2fQgeY9N5a1EuSUXYxoRb5cqypxSfZH4zzArEtVAy+4ZAjk+00uMqL6x+Y98ZcOAk8KCQb0kz9Mq6T9UBAW4mf6Hs6pBNh3vpXIQTylmMKsDbDK9qg9s1shvNgzrqgeufVOiAYfO+hbVDpshcM/fZrMGki4Iy7BqXnWNE0TaDCRSYGOf6WTjkDz4C/CWeehn/J6ZAAAAAElFTkSuQmCC>

[image9]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAALoAAAAYCAYAAABN2ucUAAAFFUlEQVR4Xu2aaahVVRTH/5Y0SJQGDSSFNIgRDTQZhL5mykhBoj4UZCNJkxH4wSQl/CBBI/WhqHwNWKZlAzQR8RopSButKCixsnKWTM3KWv/W3tx11tvnvnsf99x70/2DP/fs/z7nnn3uXneftfc5QCaTyWQymUwmk+k2hog2iP4xWlvYQ/kbtXpuZ1rHBNECbw7A4aIPof3xhqtrB/NRjIntosWFPYDzQ13UqmJ1Z5gHbcxpzrewPtMapot+Qy0InilW16UHxb44zpXbSWx/GWejM3/EUqZAG3yr8yMviE7wZqYlNBvo3H+q87aJPnBeOxgo0OvVdYTDoI162VcIw0QrvZlpGc0E+v7Q/flpeT347eYHlJ+X1zTWm90AG7zRm9DRIlMdzQT6bUgH1jyk/aphrs7zHu/8PUW/OK9rSN2GrhTNdF6mtTQT6M+jfx+RB5D2q+Y66HlvcP4frtxVpALdl3dGLhY9UaLHRb3QEfUR0cOie/87qnH4Gy/0ZglvI90nPCf9kb6iYo6FnteuGk0RzTblrsMH+pei/Ux5R+FBpIOlU7Atz3qzhJgqeO6H+kN9heHEJtQMPO+PrpxivTcqYi9veLag1khOTt81dd1K2Y86EIM9rgrYlue8WUJZjs67Scq3TGxCu4ZjGsEOkF+IDjB1lpu8UQH7QNf068L1Tjb4kPD5f2Aw7bxW9KY363CW6I4mNEcPaxheA3PvRjgVun+3rLqQGOiHit53de3mbjSQOs6CNphLRue5Osun0JxstfEOhj5RfRG19dyrRR9Db4VLUFuifEz0q2iU6B3RuuAT5sNrRK+iOJMfL/pZ9JLoCtR+XDuakANFm6E589PGP0q0HNoGrgb0mLpOw/bzOUWKk9B/RYP7T3beJhR/x3aS6gcL42qZ6MhQPhrav9dAU7FHRT+FOsI0jKnQCNHn0OvaN9Qx5v4K22Qu9IEZse2ou+JzOnSnerkU6+NtLV4YG87gjLCR50BvxzeLVgQ/7n8jtGNZz8CMfq/oybBN4hO1W1D78/Axc0yploomhW1yjOhPU44z/4NQfG2hrEM6wW7Q9rznKwKpAHoNxc7maxzcZ5Tx2gnbwvOf6ysCl4nuhI62hAPpGBSvy27zoSWDf1Eo8/oYk3yaTMqOS5WTcCLDHfnFKTiJ+86b0GMYsBGO7Fx2IhyFUw8NeIyfONF7BXoOG/Bljfc+yxwB+A7I16Ldg88gvzTuhP7HdYLroYMDRzJ2PAcHjkKcJ1m4bEh5eFf9HRoMvB6mV52iD+n3oyz+N2f/zjBlX89ynFRyII319MoCfTgayM8bgQFzoTeRbmRq25LyU56/MIv3fTli/atEb5lypnqYgvgXAdknvJsRvlri/yi2z3jn512MMO29PWxzvmJXe+4S3WfKg6YPmpJEYtDbRk2D5t2RVPAdAX2hyeP35ahFUv4Zoq9C+fvwyX+zXS3gBI3Y43kLPBO1YzPV0ye6BLpiFLF98gk0Be0NZaaatt5u847dE7aZzjJzeCqU+Wfiig9fWTkleIOGaQVXCPgZby0nQ09C7/LgEd5O7zHlCFclLvKmME60FTphnGV8Trz43bxITj4ifDWBk90IHzsz2D+C/rgRTuaYJnwDndx9i/yCWjthv3IyGgN0D+jiRIQDJvt2dCg/BM3RP4MuWuwSfMKBjOkd531cAGFqzDckyQXQvp8dyplMV8MRfG9vZjI7Ehz1Geh8tSCTyWQyGce/db1n3L7WAQwAAAAASUVORK5CYII=>

[image10]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAD4AAAAYCAYAAACiNE5vAAACnklEQVR4Xu2XS6hNURzG/94kjxtRJI8yEkZXIsRAMlSKgW6KMqIoj0uYKJlJCTOPUgplIKKYkMLAQCnlRigKyStv32evvc/fd/brPCb7Or/6Ouv//dda+7Vex6xDB7JcjQqyRo0iNkE71awgM6AHamYxBXqpZoU5DB1XM43f0HA1Kw6fKZcF0Fc1+wGnrWDIf7f+MbeVMVbw1ZkcoaZjJXQCGhvi1dBJaFBSo31wgT2qJpikRkn4bKPVJKMs/618gsZBQy2qdwVaBi0JcTu5Bi2Cblj91OO11olXBrbbpSZZatkPcBGa5WLWe+3KP12uVQZA50KZff9wubnBawa24+isY71ld9orMettCOV2D/Np0OBQ5nXW1lJ2KXjN8AW6oybpsXKdzrNy9Vplr9Vfh/E78crCqXpfTTLf6i+UxlUrV69VfgV5eN2t4pWFbS+oSbos+4E4n5+GMuu8cjmusn4LfA59cPEti+athzvHFvEUXuesi7uDNzDE+6Cb0OwQ038TymmwrU7ZBCa5aiv0ubXMDOU+ycVcTvHSXiY9itMmC54p3rqYX9/3tRA6Au0P8R7LP5qyLT9uKkxuUxPctijHr0c4zxg/S2rU4BYX+/HWp6yCXljGKhvgosmtjO05wuJfD714NH2GprqcZ6Sl30fCduijmg3CKcGHJ7uhMy7n4blhh5oOnhliePDgjc9xHikaWTHHoPNqKuwg3k6age2HhDJXUu7/fbV0Qt7XZh/+QdjPexcTvphvoTzeovqc5xOSGjXyXkrCCuixmg3Av7Ucohzui6GHVj8EedPXxfPwRieHMk9xT1zOc9ei6ceTHF/OvX/Tf+G2eEDNLA5BG9VsI8PUSOEgdAqarokGmAg9UrOIHjUqyGY1OvzP/AEG5JfTQC70BgAAAABJRU5ErkJggg==>

[image11]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADwAAAAYCAYAAACmwZ5SAAACoklEQVR4Xu2XS6hNURjHP4+E6HrVRcyQUgYGkgnuQDIxkoFyE0pGouRRKKKUJEIiGcjAQEliYIbyKCIJyWNAKI8ij+v1/++11rHuf6+9z9l1Jrt7f/XvrO//fWft75yz1jp7m/XTN1moRo0YDI1Rs4y10GY1a8YnaKSaKSZDr9WsKX/VSMGioWrWlD3QHTVj5kI/1Kw5/AEHqBnosfrvXeU3tFvNAL+NYWpGLIaOQ6N8vBQ6DQ1qVLSHmdBZaLT4PH3DtVvlGPRLTcITrWyTf4XGQkPM1V2GuqB5Pm4XnHO/pedl/Ey8ZnCb6jwZC6wgAc5DM6KYde+iMZdNuwg9nIrGAcbrxGvGeMvPk7HSChJgq8SsW+3HZcu5G/pu1c6F+f6V13gc+bO8lzqADpvLccmnSH4uNpdMCLOttboAa7kNqjDc3PviVXXRe0VUzs2xgoRwxVqrC1SpDRy0/PsYfxQvMB36pqan0/JzZfBETCbM7deXfsyat1FuouWX7APoDHTI0o1sV0N4ZPleGG+IYp7W7OsedBXaEeViSn9IJlLLj/4RaKofP5dcDOMRfnwD2vk/lcEDkDWXxI8JezJw08cDfcx9HOc5Lro75JeuPTZgYqOa5hpn7rqPubQYv2pUOFZ5P5BqhE8x732ujIfmaqi7/jXA656I4rK5eDO1V83AJuiLmhXg8joZxWWNfFYjgidyDOc5JzEfcsgUc/8ERZT1kMGCouO9GdugFX68DPoJTbD8fNOg5eIFblvvJg9ITHgTFLgF7YKORl6A/dxXU1kEPVWzAmzmBTTJ3A3JtV5Zxx81Ip5AW/w4bBH9rx9n7iGHhyfv/j6Yq1X0iypkH7RGzTaSunmIWQ9dgJZoogJvoA41y+hWo0bwASjs8X76HP8A8ZGfL7wOQQcAAAAASUVORK5CYII=>

[image12]: <data:image/png;base64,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dniCbf2Sexf/OzFMKeWqdJ2z0nQSa6X4MVjP3WPkglCqs2i+tOJQN7yODrDq/OQX2rzOOdXvQ9d1RoyYk7YEGy/+rmq7eRj64dxZ+aro0rHf0YYnIvmtls137PG1Bl1OsarDAsikIHciopkKbVQRr9Odbrj0u4msBdoKUK/PRUwV2qrlhzu9247wExZk6M37EatyhfSSY9n80FgFvp1FdRjiQ5fvt70sxGXkYGdFyRzHTzV6bneyzmgXxvHksAlyCSIvMqri5oHPasRq9lUgo0m7Q85VqdcvCdVNOY+eP6ZStd46HDOl8v5eI3PRF1Wj77WquQoleL79G+s6vh6mJJ3/1OHx3KZXLvOVOnqIyBqg7cgmoZqXTgRt2hqpi5TwOYRYXbzd0Vlqk+QE2eFWtSejuj5rqz7eX+xJ4RUxUkQ2B73ecgPfTUDJQxc6KKzby1dWKzfmXifHxIg1R4csviFGh6PTbbo96rKrZ0VERERERERERERERERERERERERERERERERERERERERERERERERERERERERERERERERERERERERERERERERERERERERE1sD/AQ0iELDZoMTuAAAAAElFTkSuQmCC>

[image13]: <data:image/png;base64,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>

[image14]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADoAAAAYCAYAAACr3+4VAAACeElEQVR4Xu2XP2gUQRTGn38QBRVFMCIRFEyjQsBCJEUkFkGChRaCIhhCFAQ7BQkiaGWRJk0IJCDE2kIiSKKVjSKChSAoCIoimkRUBP+boO9zZsK7b2fubu8OYfV+8HH7vjf7dmZ3dnZOpMn/QTcbBSB3n0+qBtgsAMtUH9lMsUn1ms0CcVD1gM0Yv1TL2SwYGEMLm5YO1Xc2C0i/6iublp9SzHczBp5qEiRXsGnoUY2p1vj4kOqKaslCi/rZrxpXLSV/lbjFplowFvQ3AwqVuwufVevEXQztplR7VXt83AguqHr9L9dEfJm8cvxQ3WQTdEm2eOCaaruJ0W7WHM+bXD288b/PpLQvi328zXiVeKJ6wSbok/RAz1GMdsf9caOm7SLVFn+M+qMmd9p7eZiUxDmYMtEEsUuqa1crneLq2xuITUDea96QxDm7JZEgMO+raVcrDyVbH/F18irxWPWeTbBWshcI4H0M8x1tZkxuo2Q/SRPips4r8jE9z5PHoH54VwGeLLydxlspbnHEin/P+JZvqltsBlAwtoTDH1G1+ePnlLN8UbX6Y+RWm9w77501HvNISmuGcwLrTdxOOQv8A2wGkDzDpnJXXO6Ojz/4+OVCC8cR76dAx9Dx6GpoeCuuDp4KbpytOac6ZuIU5frx505/YjMH91XDbEbAtE6xlWJ0+BTFlTgspdM/CgrxrqRaLqoumXiHarOJAT5jYWoz2GfbgeBfCA+MY2xcGLTZwCazT/WUzRygc1iMsICF76Jlmg0DOojdFhgSt+Aw2KJi1mGAscUGG5/bbKYYVJ1g8y+BVfmquM9dXrCDit2csvSyUQCOstHkX+Y3/SCQ3HULl4oAAAAASUVORK5CYII=>

[image15]: <data:image/png;base64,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>

[image16]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABoAAAAYCAYAAADkgu3FAAABHUlEQVR4XmNgGAVDDcwG4k9A/B8Jv0JRwcDwBUkOhL1RpUkDMEOwgSYgPo8uSA5gZIBYcgtdAgguA7EvuiC5IJsBYlE4khgTEP8DYi4kMYrBSwbUYDME4qdIfKoB5PiZBmUfQ0hTD4AMvsAA8ZkWlI8rYZANYPHzB0lsCVQsH0mMYvCaAbvrqe4rXAa+ZYCIK6JLkAOYGSCGnUaXAAJVBojce3QJINAF4h1AnAbEy4B4HgOBVNrPADEsFF0CCmC+FUQTfwzEGlA5GMAWKmBXgMq3d1D8lQGSOWFAhgHiE5ArQYaC1N5DkgcBUIKpQuJjtYgaAGQwG5RtzACJU5oAZB+A8qA/EC9AEqMK4ADis0j8EAZI4auGJDYKhgAAAM7iTOJRyOqmAAAAAElFTkSuQmCC>

[image17]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABYAAAAXCAYAAAAP6L+eAAAA60lEQVR4XmNgGAX0BhOA+CMQ/4fi70D8Dk1sFVw1GQBmCDqQZ4CI70KXIBaANB9HF4QCXJYSBBEMEI3u6BJAwMlAgcHXGHBrXM8AkQtAlyAG4HKRIwNEfCK6BLEAZvAHIH4PxD+g/MtALIykjiQAC98kdAlKAa5goBgQa3AYEDNB2a5AzI4khwFUGCCGzkWXQAMFUBqkdgaUDcqhGOEfCMQnGRCuBUXYfhQVqACU5FSB+AuS2C8glkDikw2WAnE1Ep+Y4CMKgAxig7K9gfgGlC8GV0EmQHZhPxDHAPF1JDGyAXpE6aLxRwECAADwvDzHL1ijNQAAAABJRU5ErkJggg==>