
## Testing Conditions
Each of these testing scenarios were run over 10 second periods, on an Asus zephyrus g14 ( AMD Ryzen 7 5800HS with an NVIDIA GeForce RTX 3060 Laptop GPU with 6gh of Vram).
With this test I started with a 'clean' run of 0 boid objects within the scene.
After this I started with 10 and doubled from there.
Within this I will log the average delta time or seconds between each frame to compile performance results.

## Test results
Expected test result: Compute shadeded boids will outperform the OOP at every evel

Actual result: 
![Result graph](https://i.imgur.com/T3DTJ4T.png)
Within this graph you can see that on the whole compute shaded boids seemed to outperform OOPs both in terms of how many could fit on the screen without causing a crash as well as keeping a low deltatime during the test. 
This is with a caviat however, if you look closely at the lower number of boids you can see that the OOP boids seem to have outperformed the compute shaders.
This result likely because the CPU was able to perform these tasks faster serially than the GPU was able to do the same parallel.

