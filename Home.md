Welcome to the 2.3_AdvancedTools_Boids_OOP_vs_Compute wiki!

## The goal
This repository is created for my assignment Advanced Tools. Within this subject I was tasked with researching development techniques or tools to further my knowledge as a developer
For this I chose to evaluate compute shaders versus standard Object oriented programming techniques.

## The approach
I decided to use a testing scenarios with boids as it will put a significant strain on both the targeted hardware (CPU for OOP and GPU for Compute shading).
After this test I have also decided to see how much the view directions of the Boids compared with how many obstacles are in the scene impact the performance. Within the next few pages you will find how my test results alongside the conclusions.

## What are Boids?
Boids are an artificial life simulation using flying objects will flock that will use these three rules: Seperation: Wanting to avoid overcrowding the flock, Alignment: following the direction of the flock, Alignment: wanting to be as close to the center of fellow flockmates.
These 3 rules create a naturally behaving flock of flying objects. Apart form being visually pleasing to see they also demand quite a bit of processing power in larger number creating a perfect scenario for these tests.
[[Source]](https://www.red3d.com/cwr/boids/)


## Why boids?
Boids are a good measurement of comparing OOP versus a compute shader because they rely heavily on mathematical formulas that can be used on the CPU aswell as the GPU. This allows for a fair comparison of the performance of OOP and compute shader. There are also a lot of interchangable variables within these algorithms meaning I can test out a lot of different scenarios that might impact the performance. Because of this I believe that boids are the most optimal way of testing OOP versus a compute shading. 
[Source](https://direct.mit.edu/isal/proceedings/alif2016/28/322/99426)

Within this project I have used two seperate boid projects:

-[Sebastian lagues boids](https://github.com/SebLague/Boids/tree/master)

-[Anuj Shresta's unity boids](https://blog.yarsalabs.com/flock-simulation-using-boids-in-unity/)

