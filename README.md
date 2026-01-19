# Sutherland–Hodgman Polygon Clipping Algorithm

This project is a **WPF application** that demonstrates the **Sutherland–Hodgman polygon clipping algorithm**, a fundamental technique in computer graphics used to clip a polygon against a convex clipping polygon.

## 📌 Features
- Button-triggered visualization
- Displays the original polygon
- Displays the clipped polygon after applying the algorithm
- Accurate geometric intersection handling
- Clean separation between algorithm logic and UI

## 🧠 Algorithm Overview
The Sutherland–Hodgman algorithm clips a subject polygon by iterating over each edge of a clipping polygon and progressively generating a new polygon that lies inside the clipping region.

Key steps:
1. Iterate through each edge of the clipping polygon
2. Test each vertex for inside/outside status
3. Compute intersection points when required
4. Build the clipped polygon incrementally

## 🛠️ Technologies Used
- C#
- .NET
- WPF
- Geometry (Point, Vector)

## ▶️ How to Run
1. Open `WpfApp1.sln` in Visual Studio
2. Build the solution
3. Run the project
4. Click the button to visualize polygon clipping

## 🎨 Visualization
- Original polygon: before clipping
- Clipped polygon: result after applying the algorithm

## 🎓 Purpose
This project was developed as part of a **college computer graphics assignment** to demonstrate understanding of polygon clipping algorithms.

## 📄 License
Educational use only.
