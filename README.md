Velocity Rush Creator Kit

An extensible Unity 6.7 offline arcade racing game creator kit.

Build your own arcade racing game using custom vehicles, tracks, checkpoints, AI opponents, and driving systems.

Features

- Arcade-style vehicle controller
- Nitro boost system
- Drift support
- Chase camera
- AI waypoint driving
- Race checkpoints
- Race manager
- Sample circuit generator
- Vehicle creation tools
- Offline gameplay foundation

Requirements

- Unity 6.7
- Unity Editor for Windows or another supported desktop platform

Installation

1. Download or clone this repository.
2. Extract the project files.
3. Open Unity Hub.
4. Select Add Project.
5. Choose the extracted project folder.
6. Open it with a compatible Unity Editor.

Add Your Own Vehicle

1. Import your legally usable 3D vehicle model into the "Assets" folder.
2. Select the vehicle model in the Unity Editor.
3. Open Tools > Velocity Rush Creator.
4. Select Build Vehicle From Selected Model.
5. Configure the vehicle and test its controls.

Note: You may need to configure wheel visuals, colliders, materials, and vehicle handling for your particular model.

Create a Sample Track

Open:

Tools > Velocity Rush Creator > Create Sample Circuit

This creates a basic sample circuit that you can customize.

Project Structure

Assets/
└── VelocityRush/
    ├── Scripts/
    │   ├── ArcadeCarController.cs
    │   ├── VehicleVisuals.cs
    │   ├── ChaseCamera.cs
    │   ├── PlayerMarker.cs
    │   ├── RaceCheckpoint.cs
    │   ├── RaceManager.cs
    │   └── WaypointAI.cs
    └── Editor/
        └── CreatorTools.cs

Packages/
└── manifest.json

ProjectSettings/
└── ProjectVersion.txt

Important Notes

This is an early creator-kit framework, not a complete finished racing game.

It does not include a complete garage, career mode, finished racing UI, vehicle collection, production-ready traffic, or original car and track models.

You can extend the project with your own original content and properly licensed assets.

License

This project is released under the MIT License. See the "LICENSE" file.

Contributions

Suggestions, improvements, bug reports, and contributions are welcome.

Create original racing experiences with Velocity Rush!
