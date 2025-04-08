# Star System Structure

## Overview

In *Voidborn*, the universe is composed of star systems, each containing various celestial bodies and structures that influence gameplay. This document outlines the design of star systems, including planets, moons, stations, and points of interest (POIs).

## Star System

A **Star System** serves as the primary unit of exploration and interaction. Each system consists of:

- **Star**: The central stellar object providing light and gravitational pull.
- **Planets**: Celestial bodies orbiting the star, each with unique characteristics.
- **Stations**: Structures offering services, missions, or lore.
- **Points of Interest (POIs)**: Locations that provide dynamic events, resources, or story elements.

## Planets

Planets are categorized based on their environment, resources, and colonization potential. Each planet has:

- **Name**: The planet's designation.
- **Type**: Classification based on environment and characteristics.
- **Colonization Potential**: Indicates the feasibility of establishing a colony.
- **Resources**: Available materials and assets on the planet.
- **Moons**: Natural satellites orbiting the planet.

### Planet Types

- **Barren Rock**: Dry, rocky terrains rich in metals and silicates. Ideal for mining operations.
- **Ice World**: Frozen landscapes abundant in water and exotic gases. Suitable for scientific research and fuel extraction.
- **Volcanic World**: Magma-filled surfaces with rare minerals and geothermal activity. Highly hazardous.
- **Gas Giant**: Massive gaseous planets composed mainly of hydrogen and helium-3. Potential sites for orbital platforms.
- **Ocean World**: Water-covered planets with organic compounds and aquatic life. May require floating habitats for colonization.
- **Earth-like**: Temperate environments with fertile land and abundant water. Optimal for colonization.
- **Ruined Colony**: Planets with remnants of past civilizations, offering opportunities for reclamation and discovery.
- **Toxic World**: Planets with harsh atmospheres and biohazards. Require specialized equipment for exploration.
- **Crystal World**: Planets with exotic crystal formations, valuable for resource extraction.
- **Artificial World**: Engineered planets with advanced technology and artifacts. Rare and significant for lore.

### Colonization Potential

- **High**: Immediate colonization is feasible.
- **Medium**: Colonization possible with terraforming or significant adaptation.
- **Low**: Colonization is challenging and may require advanced technology.
- **None**: Colonization is not possible due to extreme conditions.

## Moons

Moons are natural satellites orbiting planets, each with:

- **Name**: The moon's designation.
- **Type**: Classification based on environment and characteristics.
- **Resources**: Available materials and assets on the moon.

## Stations

Stations are structures providing various services and interactions. Each station has:

- **Name**: The station's designation.
- **Type**: Classification based on function.
- **Location**: The celestial body or orbit it is associated with.

### Station Types

- **Trade Hub**: Facilitates commerce and resource exchange.
- **Military Outpost**: Provides defense and security operations.
- **Research Lab**: Conducts scientific studies and experiments.
- **Mining Platform**: Extracts resources from nearby celestial bodies.
- **Derelict Station**: Abandoned stations offering exploration opportunities and potential hazards.
- **Faction Headquarters**: Bases of operations for in-game factions, offering missions and influence.

## Points of Interest (POIs)

POIs are locations that provide dynamic events, resources, or story elements. Each POI has:

- **Name**: The POI's designation.
- **Type**: Classification based on its nature.
- **Description**: A brief overview of the POI's significance.

### POI Types

- **Anomaly**: Unusual cosmic phenomena affecting gameplay.
- **Wreck**: Remains of ships or stations, often containing valuable loot.
- **Wormhole**: Stable or unstable portals leading to other parts of the galaxy.
- **Ancient Structure**: Relics of past civilizations, offering lore and resources.
- **Event Site**: Locations hosting dynamic events or missions.

## Example Star System

```json
{
  "id": "alpha-centauri",
  "name": "Alpha Centauri",
  "star": "Yellow",
  "planets": [
    {
      "name": "Tarnis",
      "type": "Earth-like",
      "colonization": "High",
      "resources": ["Water", "Iron", "AncientData"],
      "moons": [
        {
          "name": "Tarnis-B",
          "type": "Barren",
          "resources": ["Iron"]
        },
        {
          "name": "Tarnis-C",
          "type": "Ice",
          "resources": ["Ice", "Water"]
        }
      ]
    },
    {
      "name": "Xenor",
      "type": "Gas Giant",
      "colonization": "None",
      "resources": ["Helium-3"],
      "moons": []
    }
  ],
  "stations": [
    {
      "name": "Xenor Prime Station",
      "type": "Mining Platform",
      "location": "orbiting Xenor"
    },
    {
      "name": "Tarnis Gate Command",
      "type": "Military Outpost",
      "location": "orbiting Tarnis"
    }
  ],
  "pois": [
    {
      "name": "The Shattered Rift",
      "type": "Anomaly",
      "description": "A gravitic distortion field that disrupts sensor operations."
    },
    {
      "name": "Derelict Freighter AX-7",
      "type": "Wreck",
      "description": "A scavenger's dream, but beware of lurking defense drones."
    }
  ]
}
```
## Implementation Notes

- Procedural Generation: The diversity in planet types, moons, stations, and POIs allows for procedural generation, ensuring unique and engaging gameplay experiences.
- Player Interaction: Stations and POIs offer points of engagement, providing missions, resources, and narrative elements.
- Expansion: This structure is designed to be flexible, accommodating future additions such as faction dynamics, dynamic events, and more complex colonization mechanics.

## Conclusion

The design of star systems in Voidborn emphasizes diversity and player engagement. By incorporating varied planet types, moons, stations, and POIs, the game world becomes a rich tapestry of exploration and discovery.

---

This markdown file provides a comprehensive overview of the star system structure, ensuring consistency and clarity in the game's universe design. Feel free to expand upon each section as development progresses, adding more details and mechanics to enrich the gameplay experience.
