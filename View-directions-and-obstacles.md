
## Testing conditions
Each of these testing scenarios were run over 10 second periods, on an Asus zephyrus g14 ( AMD Ryzen 7 5800HS with an NVIDIA GeForce RTX 3060 Laptop GPU with 6gh of Vram). 1000 boids will be created in this scene with 300 view directions, this number will double each run until 153600 view directions has been reached. This test will be performed with 0, 75 and 150 different obstacles within the scene.

## Test Results
Expected Result: neither the view directions nor the obstacles will have little to no effect on the performance.

Actual result:
![Graph_ViewDirections](https://user-images.githubusercontent.com/47352925/227261314-11a346ca-3b0b-42ee-80a8-2dbbb0754e1f.png)
From the graph you can see that the amount of view directions and obstacles do impact the performance eventually.
yet the primary impact source seems to be the view directions, which isn't surprising as in the worst case scenario every boid could be firing over 100000 raycasts each frame. This leads me to believe that if I were to say double the obstacles it wouldn't nearly impact the performance as much as the viewing directions would. 