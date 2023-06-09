## CUDA
Matrix multiplication computation using GPU with CUDA framework
```cuda
#include <helper_cuda.h>
#include "helper.h"
#include "device_launch_parameters.h"
#include <cuda_runtime.h>

__global__
void matrixMultiply(FLOAT_TYPE* output, const FLOAT_TYPE* input1, const FLOAT_TYPE* input2,
  const int m, const int n, const int k)
{
  __shared__ FLOAT_TYPE shared[TILE_WIDTH_RATIO_K][TILE_WIDTH_N];
  FLOAT_TYPE partialOutput[TILE_WIDTH_N]{};

  for (int iter{}; iter < (k - 1) / TILE_WIDTH_RATIO_K + 1; ++iter)
  {
    //Load into shared memory
    int smX = threadIdx.x % TILE_WIDTH_N;
    int smY = (threadIdx.x / TILE_WIDTH_N);

    int tgtX = smX + blockIdx.y * TILE_WIDTH_N;
    int tgtY = smY + iter * TILE_WIDTH_RATIO_K;

    shared[smY][smX] = (tgtX < n&& tgtY < k) ? input2[tgtY * n + tgtX] : (FLOAT_TYPE)0.0f;
    __syncthreads();


    for (int y{}; y < TILE_WIDTH_RATIO_K; ++y)
    {
      int regY = iter * TILE_WIDTH_RATIO_K + y;
      int regX = blockIdx.x * TILE_WIDTH_M + threadIdx.x;

      for (int x{}; x < TILE_WIDTH_N; ++x)
      {
        partialOutput[x] += input1[regY * m + regX] * shared[y][x];
      }
    }
    __syncthreads();
  }

  //store into output
  for (int i{}; i < TILE_WIDTH_N; ++i)
  {
    int outY = blockIdx.y * TILE_WIDTH_N + i;
    int outX = threadIdx.x + TILE_WIDTH_M * blockIdx.x;

    if (outX < m && outY < n)
    {
      output[outY * m + outX] = partialOutput[i];
    }
  }
}

void matrixMultiplyGPU(FLOAT_TYPE* C,
  FLOAT_TYPE* A,
  FLOAT_TYPE* B,
  int numARows,
  int numBColumns,
  int numAColumns)
{
  dim3 dimGrid((numARows - 1) / TILE_WIDTH_M + 1, (numBColumns - 1) / TILE_WIDTH_N + 1);
  dim3 dimBlock(TILE_WIDTH_M, 1);

  matrixMultiply << <dimGrid, dimBlock >> > (C,
    A,
    B,
    numARows,
    numBColumns,
    numAColumns);

  getLastCudaError("matrixMultiply failed\n");
  cudaDeviceSynchronize();
}
```

## Compute shader with Vulkan
### Kirsch edge detection
Simple image manipulation by performaing kirsch edge detection algorithm  
![](https://github.com/DerwinYan/Portfolio/blob/main/gpgpu/kirsch.png)  
```glsl
#version 450

#define BLOCK_SIZE 16
#define MASK_SIZE 3
#define SHARED_SIZE (BLOCK_SIZE + MASK_SIZE - 1)
#define MASK_RADIUS (MASK_SIZE / 2)
 

layout (local_size_x = BLOCK_SIZE, local_size_y = BLOCK_SIZE) in;
layout (binding = 0, rgba8) uniform readonly image2D inputImage;
layout (binding = 1, rgba8) uniform image2D resultImage;

const float kirsch[8][3][3] = {
        {
         {5, 5, 5},
         {-3, 0, -3},           /*rotation 1 */
         {-3, -3, -3}
         },
        {
         {5, 5, -3},
         {5, 0, -3},            /*rotation 2 */
         {-3, -3, -3}
         },
        {
         {5, -3, -3},
         {5, 0, -3},            /*rotation 3 */
         {5, -3, -3}
         },
        {
         {-3, -3, -3},
         {5, 0, -3},            /*rotation 4 */
         {5, 5, -3}
         },
        {
         {-3, -3, -3},
         {-3, 0, -3},           /*rotation 5 */
         {5, 5, 5}
         },
        {
         {-3, -3, -3},
         {-3, 0, 5},            /*rotation 6 */
         {-3, 5, 5}
         },
        {
         {-3, -3, 5},
         {-3, 0, 5},            /*rotation 7 */
         {-3, -3, 5}
         },
        {
         {-3, 5, 5},
         {-3, 0, 5},            /*rotation 8 */
         {-3, -3, -3}
         }
    };

//two extra row/col
shared vec3 sData[SHARED_SIZE][SHARED_SIZE];

void main()
{
  //Load shared data
  for (int iter = 0; iter <= (SHARED_SIZE * SHARED_SIZE) / (BLOCK_SIZE * BLOCK_SIZE); ++iter)
  {  
    uint tID = gl_LocalInvocationID.y * BLOCK_SIZE + gl_LocalInvocationID.x + iter * (BLOCK_SIZE * BLOCK_SIZE);
    uint sharedX = tID % SHARED_SIZE;
    uint sharedY = tID / SHARED_SIZE;
    uint uvX = gl_WorkGroupID.x * BLOCK_SIZE + sharedX - MASK_RADIUS; //Offset by half mask width
    uint uvY = gl_WorkGroupID.y * BLOCK_SIZE + sharedY - MASK_RADIUS;
    if (sharedY < SHARED_SIZE && sharedX < SHARED_SIZE)
      sData[sharedY][sharedX] = imageLoad(inputImage, ivec2(uvX, uvY)).rgb;
  }
  memoryBarrierShared();
  barrier();

  //Perform convolution
  vec3 maxSum = vec3(0.0);
  for (int mID = 0; mID < 8; ++mID)
  {
    vec3 localSum = vec3(0.0);

    for (int y = -1; y <= 1; ++y)
    {
      for (int x = -1; x <= 1; ++x)
      {
        //Thread ID shift right and down once to centralize in shared memory then add y and x 
        localSum += sData[gl_LocalInvocationID.y+1 + y][gl_LocalInvocationID.x+1 + x] * kirsch[mID][y+1][x+1];
      }
    }

    maxSum = max(localSum, maxSum); //GLSL does component wise max
  }

  imageStore(resultImage, ivec2(gl_GlobalInvocationID.x, gl_GlobalInvocationID.y), 
    vec4(min(max(maxSum / 8, 0), 1.0), 1.0));
}
```

### Histogram equalizer
Image manipulation using histogram equalizer. Program makes use of 3 compute shaders and synchronizing memory in between shaders. A scan of all pixel values is computed into different buckets. A scan function is performed to calculate the CDF of each bucket. Finally we equalize the buckets and apply the weight to each pixel in the image.  
![](https://github.com/DerwinYan/Portfolio/blob/main/gpgpu/histoEq.png)  

Computing histogram
```glsl
#version 450

#define BLOCK_SIZE 16

layout (local_size_x = BLOCK_SIZE, local_size_y = BLOCK_SIZE) in;
layout (binding = 0, rgba8) uniform readonly image2D inputImage;

struct Histogram
{
  uint bin;
  float cdf;
};

layout(std430, binding = 2) buffer outHistogram
{
   Histogram histo[256];
};

shared uint sData[BLOCK_SIZE * BLOCK_SIZE];

void main()
{
  //initialize shared memory to 0
  sData[gl_LocalInvocationIndex] = 0;

  memoryBarrierShared();
  barrier();

  //Load and calculate into shared mem then 1 time good 1 send back to global memory
  //Load data into shared mem
  vec3 pixel = imageLoad(inputImage, ivec2(gl_GlobalInvocationID.x, gl_GlobalInvocationID.y)).rgb * 255.0;
  float yValue = pixel.r * 0.299 + pixel.g * 0.587 + pixel.b * 0.114;

  yValue = clamp(yValue, 0.0, 255.0);
  atomicAdd(sData[int(yValue)], 1);

  memoryBarrierShared();
  barrier();

  //Add back into global memory
  atomicAdd(histo[gl_LocalInvocationIndex].bin, sData[gl_LocalInvocationIndex]); 
}
```

Performing CDF scan
```glsl
#version 450

#define BLOCK_SIZE 256

layout (local_size_x = BLOCK_SIZE, local_size_y = 1) in;
layout (binding = 0, rgba8) uniform readonly image2D inputImage;

struct Histogram
{
  uint bin;
  float cdf;
};

layout(std430, binding = 2) buffer outHistogram
{
   Histogram histo[256];
};

shared uint sData[256];

void main()
{
  vec2 imgSize = vec2(imageSize(inputImage));

  //CDF accumulates integral bin values first before doing a single floating point division for more speed
  sData[gl_LocalInvocationIndex] = histo[gl_LocalInvocationIndex].bin;

  //Using Hillis-steele parallel scan 
  //  (Work inefficient but step efficient as num processors match num data)
  for (uint stride = 1; stride <= gl_LocalInvocationID.x; stride *= 2)
  {
    memoryBarrierShared();
    barrier(); 

    uint pdf = 0;
    if (gl_LocalInvocationIndex - stride >= 0)
      pdf = sData[gl_LocalInvocationIndex - stride];

    memoryBarrierShared();
    barrier(); 

    sData[gl_LocalInvocationIndex] += pdf;
  }

  memoryBarrierShared();
  barrier(); 

  histo[gl_LocalInvocationIndex].cdf = float(sData[gl_LocalInvocationIndex]) / (imgSize.x * imgSize.y);
}
```

Performing pixel equalization
```glsl
#version 450

#define BLOCK_SIZE 16

layout (local_size_x = BLOCK_SIZE, local_size_y = BLOCK_SIZE) in;
layout (binding = 0, rgba8) uniform readonly image2D inputImage;
layout (binding = 1, rgba8) uniform image2D resultImage;

struct Histogram
{
  uint bin;
  float cdf;
};

layout(std430, binding = 2) buffer outHistogram
{
   Histogram histo[256];
};

const mat3 YuvMat = mat3    //GLSL is column-major!!!
(
   0.299, -0.169,  0.499,
   0.587, -0.331, -0.418,
   0.114,  0.499, -0.0813
);

const mat3 RgbMat = mat3
(
  1.0,    1.0,   1.0,
  0.0,   -0.344, 1.772,
  1.402, -0.714, 0.0
);

float ColorCorrection(float currentCDF, float minCDF)
{
  return clamp((currentCDF - minCDF) / (1.0 - minCDF), 0.0, 1.0);
}

void main()
{
  float cdfMin = histo[0].cdf;

  vec3 pixel = imageLoad(inputImage, ivec2(gl_GlobalInvocationID.x, gl_GlobalInvocationID.y)).rgb;
  vec3 yuv = YuvMat * pixel;
  yuv.x = ColorCorrection(histo[int(yuv.x * 255.0)].cdf, cdfMin); //map Y value to [0,255]
  vec3 newRGB = clamp(RgbMat * yuv, 0.0, 1.0);

  imageStore(resultImage, ivec2(gl_GlobalInvocationID.x, gl_GlobalInvocationID.y),
    vec4(newRGB, 1.0));
}
```