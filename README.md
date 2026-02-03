# LiRaVH_Lab
A project developed in Unreal Engine 5.3.

## Project Description
This project, developed as part of the Learning in Real and Virtual Humans Lab (LiRaVH_Lab), demonstrates the creation of an autonomous AI agent in Unreal Engine 5.3. The project progresses through a series of labs to build an agent with increasingly complex behaviors, focusing on navigation, environmental interaction, and simulated psychological phenomena.

Core features include:
*   **Autonomous Navigation:** The agent, or "walker," uses an AI Controller and Behavior Tree to navigate the environment, moving to random locations within a defined area.
*   **Dynamic Object Spawning:** The world is populated by objects dynamically spawned into the level. These objects have a limited lifetime and can be created in controlled numbers.
*   **Habituation and Dishabituation:** The agent demonstrates habituation, a form of learning where its response to a repeated stimulus (such as encountering a specific object) decreases over time. The response can be recovered through dishabituation.
*   **AI Perception:** The agent uses the `AIPerception` system to "see" objects in its environment. This allows it to detect and react to specific stimuli based on sight rather than simple collision.

## Engine Version
This project is built with Unreal Engine 5.3. Please ensure you have this version or a compatible one installed.

## Setup Instructions
1.  **Clone the repository:**
    ```
    git clone <repository-url>
    ```
2.  **Generate project files:**
    *   Right-click on the `LiRaVH_Lab.uproject` file.
    *   Select "Generate Visual Studio project files".
3.  **Open the project:**
    *   Open the generated `.sln` file in Visual Studio and build the solution.
    *   Alternatively, open the `LiRaVH_Lab.uproject` file in the Epic Games Launcher.

## Folder Structure
*   **/Config:** Contains the project's configuration files.
*   **/Content:** Holds all the project's assets, including maps, models, materials, and blueprints.
*   **/Source:** Contains the C++ source code for the project.

## Contributing
Contributions are welcome! Please follow these steps:

1.  Fork the repository.
2.  Create a new branch for your feature or bug fix.
3.  Commit your changes.
4.  Push your branch and submit a pull request.

Please ensure your code follows the project's coding conventions.
