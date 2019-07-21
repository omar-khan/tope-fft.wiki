This repository is migrated from [google code](https://code.google.com/archive/p/tope-fft/)

# Introduction

topeFFT is a collection of functions which can perform multi-dimensional forward/inverse FFT's on GPU using the OpenCL specification. The name tope corresponds to Torino (to) in Italy, and Peshawar (pe) in Pakistan, the two cities where this code has been partially written. 

## Project Team

The coding activity is carried out under the project titled _Dynamic Nano-Magnetization Dynamics Control for Applications in Information and Communication Technologies (**DyNanoMag**)_, funded by Italian Ministry of Education, University, and Research (MIUR), Grant No: 2010ECA8P3.

Principal Developers belonged to the research group of Prof. Carlo Stefano Ragusa, Department of Energy, Politecnico di Torino, Italy, and comprises of:

* Omar Usman Khan, Current: FAST-National University, Pakistan
* Bilal Jan, Current: FATA University, Pakistan

# Features

* Multi-Dimensional (1D/2D/3D)
* Forward/Inverse
* Complex-Complex (interleaved real/imaginary parts)
* Multiple Radix algorithms (DIT), Mixed-Radix
* In-place Transforms (separate device/host memory)
* Double-Precision Support

# Usage

The usage is very intuitive and similar to the structure of FFTW and cuFFT. Some examples are given nevertheless.

## 1D

```
int N = 16;       // Data Points
double data[2*N]; // Initial Data (interleaved real/imaginary)

/* A framework is needed for topeFFT to communicate with the GPU device.
 * Initializing this framework will get the devices, setup the context, prepare
 * command queues, compile the code, etc. All of this is needed only once
 * in any program
 */
struct topeFFT framework; // Prepare OpenCL framework
topeFFTInit(&framework); // Initialize OpenCL devices

/* Like FFTW and cuFFT, we use plans for performing the transforms.
 * Plans are designed for 1D/2D/3D transforms separately. So the right
 * plan should be chosen for the transform you require.
 * After creation, the plan must be initialized. This would setup a few
 * important pre-transform calculations/configurations
 * arg1 - OpenCL framework
 * arg2 - Plan to be initialized
 * arg3 - Data Points
 * arg4 - Flag complex-to-complex (at the moment only this is available)
 * arg5 - Pointer to data (host)
 */
struct topePlan1D plan;                          // Prepare 1D Plan
tope1DPlanInit(&framework, &plan, N, C2C, data); // Initialize 1D Plan

/* Once the plan is ready, it can be executed by the respective Exec() calls
 * arg1 - OpenCL framework
 * arg2 - Plan to execute
 * arg3 - Pointer to data (host)
 * arg4 - Flag FORWARD or INVERSE
 */
tope1DExec(&framework, &plan, data, FORWARD); // Perform Forward FFT
tope1DExec(&framework, &plan, data, INVERSE); // Perform Inverse
```

## 2D

```
int NX = 16;              // Data Points int NY = 16;
double data[2*NX*NY];     // Initial Data (interleaved real/imaginary)

struct topeFFT framework; // Prepare OpenCL framework 
topeFFTInit(&framework);  // Initialize OpenCL devices

struct topePlan2D plan;   // Prepare 2D Plan 
tope2DPlanInit(&framework, &plan, NX, NY, C2C, data); // Initialize 2D Plan

tope2DExec(&framework, &plan, data, FORWARD); // Perform Forward FFT 
tope2DExec(&framework, &plan, data, INVERSE); // Perform Inverse 
```

## 3D

```
int NX = 16;              // Data Points int NY = 16; int NZ = 16;
double data[2*NX*NY*NZ];  // Initial Data (interleaved real/imaginary)

struct topeFFT framework; // Prepare OpenCL framework topeFFTInit(&framework); // Initialize OpenCL devices

struct topePlan3D plan;   // Prepare 3D Plan tope3DPlanInit(&framework, &plan, NX, NY, NZ, C2C, data); // Initialize 3D Plan

tope3DExec(&framework, &plan, data, FORWARD); // Perform Forward FFT 
tope3DExec(&framework, &plan, data, INVERSE); // Perform Inverse
```

# How to Build

```
gcc topeSample.c -lOpenCL -lTopeFFT -L/opt/topeFFT -I/opt/topeFFT
```

# How to Cite

topeFFT (2012) General FFT Library for GPU's using OpenCL. URL: https://github.com/omar-khan/tope-fft