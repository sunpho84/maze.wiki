![A Maze](https://jgollner.typepad.com/.a/6a00e54f8d0913883301287738d367970c-800wi)

# Motivation

## Different storage layout for different architectures and situation

*  Serialization (scalar CPU): _[ Spacetime | Internal Components ]_

* SIMD CPU optimal layout: _[ Blocked Spacetime | Internal Components | Block Id ]_

*  GPU optimal layout: _[ Internal Components | Spacetime ]_
_[ Internal Components | Blocked Spacetime | Block Id ]_

*  Contraction... etc

## Generic operations acting on different kind of structures

* Covariant shift for different field

* Solving Dirac Equation for different kind of r.h.s


# Functionalities

## Decoupling of storage layout and access pattern

```cpp
Tensor<Spacetime,Spin,Color> field;       //Explicit storage layout
field(spacetime(0),spin(1),color(2))=3.0; //Direct access layout
field(spin(1),color(2),spacetime(1))=2.0; //Random access layout 
```

## Choose automatically the optimal layout for CPU or GPU

```cpp
Field<Spin,Color> spinColorField; //Implicit storage layout
//Internal representation:
Tensor<Spacetime,Spin,Color> scalarCpuSpinColorTensor; //Scalar CPU case
Tensor<FusedSpacetime,Spin,Color,FusedBlock> SimdCpuSpinColorTensor; //SIMD CPU case
Tensor<Spin,Color,Spacetime> GpuSpinColorTensor; //SIMD CPU case
```

# Going by tasks

## Computing the plaquette of a gauge configuration

```cpp
GaugeConf conf;
loadConf(conf,"conf");
```

* Structure to be used: `GaugeConf` is a `Field<LorentzSU3Comps>`

* `Field<Comps>` is a `Tensor` with components `Comps` _and_ an appropriate SpaceTime layout, e.g. Serializable, SIMD_Cpu, Gpu

* A `Tensor` can be allocated explicitly on CPU, or the location can be specified explicitly

* A different layout is used in the loading

# Geometry

##Hypercube

An Hypercube contains the notion of a n-dimensional cube, with a
given type to hold the index running on it, periodic or
non-periodic BC. It contains the functionalities to compute
volume, surface, bulk, to get the coordinates of a lexicographic
site and the site given its coordinates. These can be hashed,
such that the calculation is done at initialization only.