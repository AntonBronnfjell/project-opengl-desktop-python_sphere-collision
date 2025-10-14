# Sphere Collision Simulation

A 3D physics simulation demonstrating sphere-to-sphere collision detection and response using Python and OpenGL.

## Features

- **Real-time 3D Rendering**: OpenGL-based visualization with textured spheres
- **Physics Simulation**: Accurate collision detection and elastic collision response
- **Multiple Spheres**: Support for multiple spheres with different properties
- **Interactive Controls**: Mouse and keyboard controls for camera manipulation
- **Realistic Physics**: Gravity, velocity, and momentum conservation

## Requirements

- Python 3.7+
- OpenGL 3.0+
- Required packages:
  ```
  pygame
  PyOpenGL
  numpy
  PIL (Pillow)
  ```

## Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   pip install pygame PyOpenGL numpy Pillow
   ```
3. Run the simulation:
   ```bash
   python SphereCollide.py
   ```

## Usage

### Controls
- **Mouse**: Look around (hold left click and drag)
- **WASD**: Move camera position
- **Space**: Pause/unpause simulation
- **R**: Reset sphere positions
- **ESC**: Exit application

### Simulation Parameters
- Sphere radius: Configurable in source code
- Gravity strength: Adjustable physics parameter
- Collision elasticity: Realistic bounce behavior
- Number of spheres: Scalable simulation

## Technical Details

### Collision Detection
- Sphere-to-sphere distance calculation
- Bounding sphere optimization
- Efficient spatial partitioning

### Physics Engine
- Verlet integration for position updates
- Conservation of momentum
- Elastic collision response
- Gravity and friction simulation

### Rendering
- OpenGL 3D sphere rendering
- Texture mapping support
- Smooth camera transitions
- Real-time frame rate optimization

## File Structure

- `SphereCollide.py` - Main simulation engine
- `Objects.py` - Sphere and physics object classes
- `ModuleGetInput.py` - Input handling module
- `GL.pyw` - OpenGL initialization and rendering
- `Data/` - Texture assets and resources

## Performance

- Optimized for 60+ FPS with multiple spheres
- Efficient collision detection algorithms
- GPU-accelerated rendering

## Author
Antonio Escalante <antonbronnfjell@outlook.com>

## License
Educational project for computer graphics and physics simulation learning.
