# 3D OpenGL Renderer - Computer Graphics Coursework 2

Advanced 3D rendering application built with modern OpenGL, implementing the complete projective graphics pipeline for real-time rendering. Features terrain visualization, lighting models, animation systems, and collaborative development practices.

## 🎯 Project Overview

This collaborative computer graphics project implements a comprehensive 3D rendering application using modern OpenGL. The application showcases an interactive space launch platform visualization combining real Finnish elevation data with sophisticated rendering techniques including terrain mapping, lighting models, particle systems, and advanced camera controls.

## ✨ Key Features

### 3D Graphics Pipeline
- **Modern OpenGL**: Shader-based rendering with VAOs and VBOs
- **Matrix Operations**: Custom 4x4 transformation and projection matrices
- **Perspective Projection**: Custom implementation with resizable viewports
- **Camera Systems**: First-person navigation and object-tracking cameras
- **Coordinate Transformations**: World, view, and projection space handling

### Advanced Rendering Techniques
- **Terrain Visualization**: Real Finnish elevation data from Maanmittauslaitos
- **Texture Mapping**: Orthophoto terrain texturing with combined lighting
- **Instanced Rendering**: Multiple launchpad placement without data duplication
- **Custom 3D Models**: Procedural space vehicle generation from basic shapes
- **Lighting Models**: Blinn-Phong shading with multiple point lights
- **Animation System**: Keyframe-based flight paths with smooth interpolation

### Interactive Features
- **Split-Screen Rendering**: Dual viewport with independent camera control
- **Particle Systems**: Exhaust effects with textured point sprites
- **2D UI Elements**: Custom interface with altitude display and controls
- **Performance Monitoring**: GPU timing with OpenGL timestamp queries

## 🚀 Getting Started

### Prerequisites
- C++ compiler with C++17 support (GCC/Visual Studio)
- OpenGL 4.0+ compatible graphics card
- Premake5 build system
- GLFW for window management
- Modern graphics drivers

### Building the Project

1. **Generate project files:**
   ```bash
   ./premake5 vs2022  # For Visual Studio 2022
   # or
   ./premake5 gmake2  # For GNU Make
   ```

2. **Build the solution:**
   ```bash
   # Visual Studio
   msbuild COMP3811-glcode.sln /p:Configuration=Release

   # GNU Make
   make config=release
   ```

### Running the Application

```bash
# Main 3D renderer application
bin/main-release-x64-gcc.exe

# Matrix/vector library tests
bin/vmlib-test-release-x64-gcc.exe
```

## 🎮 Controls

### Camera Navigation
- **WASD**: Move forward/backward/left/right
- **E/Q**: Move up/down
- **Shift**: Increase movement speed
- **Ctrl**: Decrease movement speed
- **Right Mouse**: Toggle mouse look mode

### Animation Controls
- **F**: Start/pause space vehicle animation
- **R**: Reset vehicle to launch position
- **C**: Cycle through camera modes (free, tracking, ground)
- **V**: Toggle split-screen mode
- **Shift+C**: Control second viewport camera in split-screen

### UI Interactions
- **Mouse Click**: Interact with launch/reset buttons
- **Real-time Altitude**: Space vehicle height display

## 🏗️ Project Structure

```
├── main/           # Main 3D application and rendering logic
├── vmlib/          # Custom vector and matrix mathematics library
├── vmlib-test/     # Automated tests for math library functions
├── support/        # OpenGL helper functions and utilities
├── assets/         # 3D models, textures, and shaders
│   ├── cw2/        # Langerso terrain and launchpad models
│   └── shaders/    # GLSL vertex and fragment shaders
└── third_party/    # External libraries (GLFW, etc.)
```

## 🔬 Technical Implementation

### Graphics Pipeline Features
- **Vertex Array Objects**: Efficient geometry rendering
- **Buffer Objects**: Optimized vertex and index data storage
- **Shader Programs**: Modern GLSL vertex and fragment shaders
- **Texture Objects**: Multi-stage texture binding and sampling
- **Uniform Buffers**: Shared transformation and lighting data

### Lighting and Materials
- **Blinn-Phong Model**: Full specular reflection implementation
- **Point Light Sources**: Multiple colored lights with 1/r² attenuation
- **Directional Lighting**: Ambient and diffuse components
- **Material Properties**: Per-object color and texture support
- **Normal Mapping**: Proper surface normal calculations

### Advanced Graphics Techniques
- **Instanced Rendering**: Efficient multiple object placement
- **Particle Systems**: CPU-based simulation with GPU rendering
- **Alpha Blending**: Transparency and additive blending modes
- **Viewport Management**: Multiple camera and split-screen support
- **Performance Profiling**: GPU timestamp queries for optimization

## 🌍 Real-World Data Integration

### Terrain Features
- **Finnish Archipelago**: 6km × 6km Langersö region visualization
- **Elevation Data**: 2m resolution digital elevation model
- **Orthophoto Textures**: Satellite imagery texture mapping
- **Geographic Accuracy**: Real-world coordinate system integration

### Data Sources
- **Maanmittauslaitos**: National Land Survey of Finland
- **Creative Commons**: Attribution 4.0 licensed datasets
- **High Resolution**: Professional cartographic quality data

## 🧪 Testing and Validation

### Automated Testing
- **Matrix Operations**: Comprehensive vmlib function validation
- **Known-Good Values**: Reference implementation comparison
- **Edge Case Handling**: Boundary condition testing
- **Performance Regression**: Automated benchmark validation

### Visual Validation
- **Interactive Testing**: Real-time parameter adjustment
- **Cross-Platform**: Windows and Linux compatibility testing
- **Graphics Hardware**: Multiple GPU vendor validation

## 📊 Performance Analysis

### GPU Profiling
- **OpenGL Queries**: GL_TIMESTAMP based timing analysis
- **Frame Timing**: Individual component performance measurement
- **Bottleneck Identification**: Rendering pipeline optimization
- **Resource Monitoring**: Memory and bandwidth utilization

### Optimization Techniques
- **Efficient Rendering**: Minimized state changes and draw calls
- **Memory Management**: Strategic buffer allocation and reuse
- **Culling Algorithms**: Viewport and frustum culling
- **LOD Systems**: Distance-based detail reduction

## 🤝 Collaborative Development

### Team Practices
- **Pair Programming**: Complex graphics feature development
- **Code Review**: Quality assurance and knowledge sharing
- **Task Distribution**: Balanced workload across team members
- **Version Control**: Git-based collaborative workflow

### Professional Standards
- **Clean Architecture**: Modular design with clear interfaces
- **Documentation**: Comprehensive code and API documentation
- **Testing Coverage**: Automated and manual validation procedures
- **Cross-Platform**: Windows and Linux compatibility

## 🏆 Academic Excellence

This project demonstrates:
- **3D Mathematics Mastery**: Advanced linear algebra implementation
- **Modern Graphics Programming**: Industry-standard OpenGL techniques
- **Performance Optimization**: Professional rendering optimization
- **Collaborative Skills**: Effective team-based development
- **Real-World Integration**: Geographic data visualization

## 📋 Assignment Requirements

### Core Features (Implemented)
- ✅ Matrix/vector functions with comprehensive testing
- ✅ 3D renderer with perspective projection and camera controls
- ✅ Texturing with orthophoto integration
- ✅ Instanced rendering of multiple launchpads
- ✅ Custom procedural 3D model generation
- ✅ Point light sources with Blinn-Phong shading
- ✅ Keyframe animation with smooth interpolation

### Advanced Features (Implemented)
- ✅ Tracking camera systems with mode switching
- ✅ Split-screen rendering with independent viewports
- ✅ Particle system with textured exhaust effects
- ✅ Custom 2D UI elements with interactive controls
- ✅ Performance measurement with GPU profiling

## 🛠️ Dependencies

- **OpenGL 4.0+**: Modern graphics API
- **GLFW**: Window management and input handling
- **Custom vmlib**: Vector and matrix mathematics
- **STB Image**: Texture loading and processing
- **Fontstash**: Text rendering (optional UI enhancement)

## 📄 License

Academic project developed as part of COMP3811 Computer Graphics coursework. Real-world elevation data used under Creative Commons Attribution 4.0 license from Maanmittauslaitos, Finland.

## 🔗 Portfolio Integration

This project is featured in my [portfolio website](https://github.com/DynoAbd786/Portfolio-website) showcasing advanced computer graphics programming skills and collaborative development experience.