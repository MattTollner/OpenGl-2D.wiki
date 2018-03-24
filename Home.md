# Artificial Life Simulation - OpenGL/C++

## Project Type - Academic Year 3
## Module Title - Programming for entertainment systems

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



