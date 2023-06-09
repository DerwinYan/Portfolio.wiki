## Overview
Low level optimizations utilizing loop unrolling and writing cache friendly code

## Loop unrolling
The goal of this program was to compute polynomial evaluation. A naive method will take too long to compute the results hence loop unrolling was decided to optimize the program. This code was written and optimized for AMD Ryzen 2700x. Zen+ architecture which has double precision floating point addition latency of 3 cycles and multiplication latency of 4 cycles. Both arithmetic operation had 2 functional units each. Everything discussed here is for x64 architecture. 

A factor of 8 was used to unroll the loop and keep the functional units of the cpu constantly at work. The graph below shows the results which allowed me to optimize all the way to 0.86 cycles per element  
![](https://github.com/DerwinYan/Portfolio/blob/main/lowLevelOpt/loopUnroll.png)  

The code snippet below shows the logic behind the optimization and the assembly code provides insight as well.
```c++
double PolynomialCompute(double a[], double x, long degree)
{
  long i;
  double result = a[0];
  double x1 = x;
  double x3 = x*x*x;
  double x5 = x*x*x*x*x;
  double x7 = x*x*x*x*x*x*x;
  double x8 = x*x*x*x*x*x*x*x;

  /*
  a + bx  + cx2 + dx3  + ex4 + fx5  + gx6 + hx7  + ix8
  res = a
  res += [x(b + cx) + x3(d + ex)] + [x5(f + gx) + x7(h + ix)]
  increase x powers by 8
  */

  for (i = 1; i <= degree-7; i+=8)
  {
    double cx = a[i+1]*x;	double ex = a[i+3]*x;
    double gx = a[i+5]*x;	double ix = a[i+7]*x;

    double bcx = a[i  ]+cx;	double dex = a[i+2]+ex;
    double fgx = a[i+4]+gx;	double hix = a[i+6]+ix;

    double xbcx = x1*bcx;
    double xdex = x3*dex;
    double xfgx = x5*fgx;
    double xhix = x7*hix;

    x1 *= x8;
    x3 *= x8;
    x5 *= x8;
    x7 *= x8;

    result += (xbcx + xdex) + (xfgx + xhix);
  }

  for (; i <= degree; ++i)
  {
    result += a[i] * x1;
    x1 *= x;
  }

  return result;
}
```

![](https://github.com/DerwinYan/Portfolio/blob/main/lowLevelOpt/loopUnrollAsm.png)

## Cache friendly code
The code below was made to convert a directed graph to an undirected one. The optimized code made use of tiling to keep the cache hot and increase hit rates.
```c++
void GraphConvert(int* G, int dim)
{
  constexpr int blockSize = 16;
  int i, j, y, x;
  int chkpt;

  //Use tiling approach to maximize cache hits, tile is blockSize * blockSize
  for (i = 0; i <= dim - blockSize; i += blockSize)
    for (j = i; j <= dim - blockSize; j += blockSize)
      for (y = i; y < i + blockSize; y++)
        for (x = j; x < j + blockSize; x++)
        {
          int value = G[x * dim + y] || G[y * dim + x];
          G[x * dim + y] = G[y * dim + x] = value;
        }

  chkpt = i;

  //Cleanup phase
  //Vertical section cleanup
  for (i = chkpt; i <= dim - 1; i++)
    for (j = 0; j < chkpt; j += blockSize)
      for (x = j; x < j + blockSize; x++)
      {
        int value = G[x * dim + i] || G[i * dim + x];
        G[x * dim + i] = G[i * dim + x] = value;
      }

  //Horizontal section cleanup
  for (i = chkpt; i <= dim - 1; i++)
    for (j = i; j <= dim - 1; j++)
    {
      int value = G[j * dim + i] || G[i * dim + j];
      G[j * dim + i] = G[i * dim + j] = value;
    }
}
```

