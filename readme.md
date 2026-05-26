# Three.js Journey - Course by Bruno Simon
## 19 - Galaxy generator
This exercise is about using particles to create a galaxy generator.
The page displays a galaxy that the user can change various parameters of:
- The amount of stars (particles)
- The size of the stars (particles)
- The radius of how far the galaxy extends
- The amount of branches the galaxy has
- The spin angle of the branches (rotation)
- The randomness of how far the stars (particles) move from the center of the branch position
- How blocky / smooth the branches are
- The color of the inside of the galaxy
- The color of the outside of the galaxy
- The speed of the rotation of the galaxy

The user can change the parameters & by using the debug UI. If hidden, it can be made visible by pressing the H key.

![A user generated galaxy with various parameters](./static/Project-screenshot.png)

### Setup instructions
Download [Node.js](https://nodejs.org/en/download/).
Run this followed commands:

``` bash
# Install dependencies (only the first time)
npm install

# Run the local server at localhost:8080
npm run dev

# Build for production in the dist/ directory
npm run build
```