# AI-Breathes-New-Life-into-Old-Photos-in-a-Flash
AI image restoration technology can restore precious old photographs, and "Diffusion Models" currently deliver the highest restoration quality. However, they are inherently very slow, requiring 300 model iterations, which results in excessive inference latency and makes practical application difficult.

To overcome this bottleneck during this hackathon, we used NVIDIA Nsight Systems to identify performance bottlenecks within the U-Net architecture and optimized it using TensorRT. As a result, we successfully reduced the inference time significantly from 2.53 seconds per image to just 1.17 seconds, achieving a 2.15x speedup.

This achievement transforms the model from a laboratory experiment into a practical tool, enabling true deployment to web pages or apps to serve the public.

For more information, please visit: https://github.com/di3n0/AI-Breathes-New-Life-into-Old-Photos-in-a-Flash/blob/main/03-Parallel.pdf
