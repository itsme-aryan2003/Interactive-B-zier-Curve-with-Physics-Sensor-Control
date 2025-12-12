Developed an advanced interactive visualization tool that allows users to manipulate Bézier curves dynamically using physics-based motion and real-time sensor inputs. Integrated a smooth rendering pipeline to model curve deformation based on forces, acceleration, tilt, and touch gestures. Implemented mathematical curve interpolation and physics simulation to create a highly responsive and intuitive user experience. The system supports multi-point control, adaptive curve smoothing, and sensor-driven animation, making it suitable for UI design tools, motion graphics, robotics path-planning, and educational visualization.

Key Features:

Real-time manipulation of Bézier curves with draggable control points

Physics engine to simulate realistic inertia, damping, and force-based movement

Sensor integration (gyroscope/accelerometer) to influence curve shape dynamically

Smooth interpolation and optimized rendering for high-performance interaction

Modular architecture suitable for mobile apps, web visualizations, and simulation tools

<img width="1316" height="827" alt="Screenshot (10)" src="https://github.com/user-attachments/assets/0640160a-8e22-4cc9-a797-4a6dc9bcdbf5" />

How to install the zip file and run it the browser at the localhost:----- FOLLOW THE BELOW STEP PROPERLY


1. Create Project Folder
bashmkdir bezier-physics
cd bezier-physics
2. Create All Files
Create these files with the content I provided in the artifacts:
package.json - Copy from "package.json" artifact
vite.config.js - Copy from "vite.config.js" artifact
.gitignore - Copy from ".gitignore" artifact
index.html - Copy from "index.html" artifact
README.md - Copy from "README.md" artifact (customize with your info)
3. Create src Folder and Files
bashmkdir src
src/main.jsx - Copy from "src/main.jsx" artifact
src/App.css - Copy from "src/App.css" artifact
src/App.jsx - Copy the React component from the first artifact
4. Create public Folder
bashmkdir public
(This folder can be empty - Vite uses it for static assets)
5. Install Dependencies
bashnpm install
6. Run Locally
bashnpm run dev
Open browser to http://localhost:5173


