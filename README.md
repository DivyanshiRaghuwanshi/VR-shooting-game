# Box Shooter VR

A 3D match-3 box shooting game developed in Unity for Virtual Reality platforms. Originally designed for Oculus Rift and Oculus Touch controllers, this project is compatible with various VR systems, including those without motion sensing controllers.

## About This Repository
This is a forked version of the original Box Shooter VR project, customized and maintained for educational and development purposes.

## Disclaimers
* **This codebase is provided as-is with no warranty.**
* This project provides a foundation for building a box shooting game, with limited game mechanics (no scoring system, no progression levels, etc.).

## Prerequisites
You will need:
- Prior knowledge of Unity development
- Experience with Virtual Reality SDK integration
- A VR SDK of your choice (not included in this project)

## How To Use
1. Download (or fork+clone) this repo, then open the BubbleShooterUnityProject folder in Unity as a Project.
1. Import the VR SDK of your choice.
1. Open one of the scenes you wish to experiment with.
1. Drag a camera rig from the VR SDK into the scene.
1. Find the Shoot Controller instance in the scene, and drag the transform of the controller into the Controller Transform field.
  * For example, if using Oculus Touch, drag in [Scene]/OVRCameraRig/TrackingSpace/RightHandAnchor to aim with your right hand.
  * Or, if using Gear VR, drag in [Scene]/OVRCameraRig/TrackingSpace/CenterEyeAnchor to aim with your face.

NOTE: Currently, only the Touch Right Trigger is supported for shooting a box.

## Tips
* Create a Layer named Poolers and hide it from any cameras. This will make sure objects are invisible while they're pooled. (The Pool Manager will automatically detect if there is a "Poolers" layer and assign/unassign the layer as needed.)
