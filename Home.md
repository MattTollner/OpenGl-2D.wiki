# Artificial Life Simulation - OpenGL/C++

## Project Type - Academic Year 3
## Module Title - Programming for entertainment systems

![](https://image.ibb.co/ebah3n/Artificial_Life_Simulation_24_03_2018_15_04_22.png)
![](https://image.ibb.co/mur0pS/Artificial_Life_Simulation_24_03_2018_15_06_00.png)
### Project Description
A 2D life simulation that simulates the basic behaviors of predators and prey. You play the role of 'God' that can spawn/remove animals at the press of a button. You can also control the weather making it rain growing grass for prey to eat.

### Project Controls
P - Spawn Prey
O - Remove Prey
L - Spawn Predator
K - Remove Predator
M - Switch from menu/game
R - Make it rain
E - Remove grass

### Project Features
- Animals have a hunger value that decreases over time that is replenished by eating
- Animals will only eat if hunger is below a certain level
- Animals have genders and will only mate with the other gender
- Animals have a fertility meeter which stops newborns breeding, same goes for animals that have just procreated.
- If predators hunger is critical they will start to cannibalize one another

### Technologies/Libraries Used
- OpenGL/C++
- GLFW
- GLEW
- SOIL - Used for rendering images
- FreeType - Used for rendering fonts
- IrrKlang - Used for loading/playing sounds
- GLM - Math library



