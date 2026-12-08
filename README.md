
# PDSAN – Perception-Driven Spatial Audio Navigation

**An accessibility-focused research prototype for non-visual navigation in dynamic 3D environments.**

## Overview

Perception-Driven Spatial Audio Navigation (PDSAN) is an experimental research framework designed to explore how visually impaired users can navigate dynamic three-dimensional environments through auditory perception.

Rather than relying on visual information or memorised environmental maps, PDSAN explores real-time spatial awareness through procedural audio, obstacle sonification, adaptive audio prioritisation and audio-based route guidance.

The prototype is developed entirely using Unreal Engine 5.7, Blueprint Visual Scripting and MetaSounds.

## Research Motivation

Traditional navigation systems face several challenges in dynamic environments:

- Moving obstacles that require motion-aware feedback.
- Silent obstacles such as walls and furniture.
- Competing audio streams that may mask critical warnings.
- Limited non-visual route guidance in complex environments.

PDSAN investigates an integrated approach to addressing these challenges within a virtual environment.

## Key Features

### 1. 3D Spatial Audio
Directional audio cues communicate the spatial location of environmental objects.

### 2. Doppler-Based Motion Cues
Procedural audio changes frequency according to obstacle velocity relative to the listener.

### 3. Artificial Sonification of Silent Obstacles
Silent environmental objects generate proximity tones that vary in pitch, pulse rate and loudness according to distance.

### 4. Adaptive Audio Prioritisation
A three-tier audio management system prioritises critical warnings:

| Tier | Category | Volume During Critical Alert |
| --- | --- | --- |
| Tier 1 | Critical alerts | 100% |
| Tier 2 | Informational audio | 40% |
| Tier 3 | Ambient audio | 15% |

### 5. Audio-Only Destination Selection
Users can select destinations through an auditory navigation menu without relying on visual interfaces.

### 6. Audio Breadcrumb Navigation
Navigation mesh-based pathfinding generates audible waypoints that guide users towards their selected destination.

### 7. Path Validation
The system periodically checks whether a valid route to the destination exists.

## Technologies Used

- Unreal Engine 5.7
- Blueprint Visual Scripting
- MetaSounds
- Procedural Audio Synthesis
- 3D Spatial Audio
- Sound Classes and Sound Mixes
- Navigation Mesh Pathfinding
- Accessibility Metadata Components

## System Architecture

The prototype consists of several interconnected modules:

- BP_AccessibilityAudioManager
- BC_AccessibilityMetadata
- BP_DynamicObstacle
- BP_SilentObstacle
- BP_AudioBreadcrumb
- MS_DopplerObstacle
- MS_ProximityTone
- SM_DuckTier23

These modules coordinate environmental awareness, obstacle detection, audio synthesis, prioritisation and route guidance.

## Getting Started

### Requirements

- Unreal Engine 5.7
- Git LFS
- Windows PC
- Headphones recommended

### Installation

1. Clone this repository using Git with Git LFS installed.
2. Run `git lfs pull` to retrieve the Unreal Engine assets.
3. Open `SpatialAudio.uproject` in Unreal Engine 5.7.
4. Open the demonstration level.
5. Press Play.

## Navigation Controls

| Input | Action |
| --- | --- |
| M | Open audio navigation menu |
| Up Arrow | Previous destination |
| Down Arrow | Next destination |
| Enter | Confirm destination |

## Research and Testing

The prototype was developed as part of an academic research project at Nirma University.

The implementation report documents 12 functional test cases:

- 9 passed.
- 1 fixed, with further verification pending.
- 2 pending.

The project demonstrates the technical feasibility of integrating multiple auditory navigation mechanisms within a game engine.

## Known Limitations

- Human participant evaluation has not yet been conducted.
- Doppler velocity unit consistency requires correction.
- The current navigation mesh is static.
- Testing is limited to a simulated environment.
- Audio cues require further perceptual evaluation.

## Future Work

- Haptic wristband integration.
- Human participant studies.
- Time-to-contact-based collision warnings.
- Advanced physically modelled spatial audio.
- Dynamic navigation mesh updates.
- Adaptive audio design using machine learning.
- Integration with real-world depth sensors.
- Mixed reality applications.

## Research Paper

**Spatial Audio Navigation in Dynamic 3D Environments for Visually Impaired Users: A Perception-Driven Framework**

Author: Jay Sanjaybhai Patel

Institute of Technology, Nirma University, Ahmedabad, India.

## Research Areas

Human-Computer Interaction | Accessibility | Assistive Technology | Spatial Audio | Game Development | Auditory Perception

## Developer

**Jay Sanjaybhai Patel**

Bachelor of Technology – Computer Science and Engineering

Nirma University, India

## Disclaimer

PDSAN is an experimental academic research prototype. It has not been clinically or empirically validated as an assistive navigation solution and is not intended for safety-critical real-world navigation.
