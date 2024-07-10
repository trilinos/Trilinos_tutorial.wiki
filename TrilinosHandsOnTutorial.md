# Trilinos Hands-on Tutorial #

## Reference and tutorial material ##

  * [Trilinos website](https://trilinos.github.io)
  * Each Trilinos package has [Doxygen documentation](https://trilinos.github.io/packages.html).
  * [Trilinos "Getting Started"](https://trilinos.github.io/getting_started.html) page.
  * See links below to slides and video recordings of tutorials from previous Trilinos User Group meetings.

### Argonne Training Program on Extreme-scale Scientific Computing (ATPESC) Tutorial ###

Presently, the most recent tutorial on Trilinos capabilities is from the Summer 2023 ATPESC tutorial.

The slides are [here](https://extremecomputingtraining.anl.gov/wp-content/uploads/sites/96/2023/08/ATPESC-2023-Track-5-Talk-5-GlusaHarper-IterativeLinearSolversAndAlgebraicMultigridWithTrilinosBelosMueLu.pdf).
The hands-on material is [here](https://xsdk-project.github.io/MathPackagesTraining2023/lessons/krylov_amg_muelu/) and uses the `MueLu_Stratimikos.exe` example from [here](https://github.com/trilinos/Trilinos/blob/master/packages/muelu/example/basic/Stratimikos.cpp).

### **WebTrilinos** Portal: Web interface to edit, build, and run C++ code ###

* **Note:** Useful for the Epetra-based Trilinos stack.  Not up to date for Tpetra-based solvers (Tpetra is the newest generation of Trilinos data services based on Kokkos, providing support for multi-core, many-core and accelerated architectures).
* WebTrilinos provides source code copy-paste of simple driver programs, compilation and linking against a pre-built copy of Trilinos and execution of the generated executable within the browser window.  This approach to use Trilinos can be particularly useful in tutorial settings since, once the browser window is launched, working with Trilinos becomes much simpler and interactive.

* WebTrilinos is available as a Docker Image.  Presently, this image is usable but not current for Tpetra-based Trilinos capabilities.
* [Instructions for getting started with Docker and the WebTrilinos Image](https://docs.google.com/document/d/13hZVrPdVrqu33VU6v6CSsNQZtd6hBp6e0VC1gWONyKY/edit)
* [Download](https://hub.docker.com/r/sjdeal/webtrilinos/) WebTrilinos from Docker Hub.

* Once WebTrilinos is running in your browser, you will see a text box in which you can paste, type, or edit C++ code.
  * That code will compile and link against a recent release of Trilinos, and run.
  * The web page will show you the resulting output.
  * Use Ctrl+A to highlight all the example code, Ctrl+C to copy it, and Ctrl+V to paste it in the WebTrilinos window.
    * You can't read or write files, but you can embed input data in your program as a string.

###  HPCLinux virtual machine (VM) ###

* HPCLinux VM with same build environment as the student shell accounts
* We won"t cover this today, but you can download it and try it at home
* *NOTE*: The VM file is *QUITE LARGE* (11116475904 bytes)
* Download locations:
* [University of Oregon (HTTP)](http://tau.uoregon.edu/livedvd/latest.ova)
* [ParaTools, Inc. (FTP)](ftp://paratools08.rrp.net/hpclinux/latest.ova)
* wopr.nic.uoregon.edu:~livetau/HPCLinux_June14.2.ova
* VM [setup instructions](http://www.paratools.com/HPCLinux) from ParaTools

### MueLu virtual machine (VM) ###

  * VM and accompanying PDF delivering the [MueLu tutorial](https://trilinos.github.io/muelu_tutorial.html)

### Build Trilinos yourself on your computer ###

* You can build your own local copy of Trilinos.  This is not a recommended approach for a first-time user, unless you are very familiar with complex software installation processes.  While we strive to make Trilinos easier to install, it is relatively difficult to install compared to other software you have probably used.  Instructions for installation are on the [Getting Started](https://trilinos.github.io/getting_started.html) page.

## Examples illustrating Kokkos thread-scalable expressions to generate Tpetra objects ##

> If using cmake to build your own application on an installed trilinos, use the top level [CMakeLists.txt](CMakeLists_Kokkos01) and create two subdirectories for the examples below with the files [CMakeLists.txt file](CMakeLists_Kokkos02) for KokkosBasic directory and [CMakeLists.txt file](CMakeLists_Kokkos03) for KokkosTpetra directory.

1. **Learn the basics of [Kokkos](https://trilinos.github.io/kokkos.html)**

    * [Lesson 1a](KokkosTutorial01): Learn how to Initialize Kokkos using functors.
    * [Lesson 1b](KokkosTutorial01b): Learn how to Initialize Kokkos using lambdas.
    * [Lesson 2a](KokkosTutorial02): Learn how to perform a reduction using functors.
    * [Lesson 2b](KokkosTutorial02b): Learn how to perform a reduction using lambdas.
    * [Lesson 3](KokkosTutorial03): Learn how to createa simple view.
    * [Lesson 4](KokkosTutorial04): Learn the basic of memory spaces.
    * [Lesson 5](KokkosTutorial05): Learn how to use atomics.

1. **Learn how to create and use [Kokkos](https://trilinos.github.io/kokkos.html) with [Tpetra](https://trilinos.github.io/tpetra.html).**

    * [Lesson 1](KokkosExample01): Learn how to initialize Kokkos.
    * [Lesson 2](KokkosExample02): Learn how to write a simple parallel for loop.
    * [Lesson 3](KokkosExample03): Learn how to construct a local tridiagonal matrix using a thread-parallel approach.
    * [Lesson 4](KokkosExample04): Learn how to construct Tpetra matrices and vectors from existing Kokkos arrays.
    * [Lesson 5](KokkosExample05): Learn how to write a simple conjugate gradients solver with Tpetra/Kokkos.

## Examples illustrating the Tpetra-based solver stack ##

1. **Learn how to create and use [Tpetra](https://trilinos.github.io/tpetra.html) dense and sparse linear algebra objects.**

    * [Lesson 1](http://trilinos.org/docs/dev/packages/tpetra/doc/html/Tpetra_Lesson01.html): "Hello world!"  Learn different ways to initialize MPI (or not) and pass an MPI communicator to Tpetra.
    * [Lesson 2](http://trilinos.org/docs/dev/packages/tpetra/doc/html/Tpetra_Lesson02.html): Learn how to make a Tpetra vector, given a communicator from Lesson 1.
    * [Lesson 3](http://trilinos.org/docs/dev/packages/tpetra/doc/html/Tpetra_Lesson03.html): Learn how to implement a simple numerical algorithm (the power method) using Tpetra sparse matrices and vectors.
    * [Lesson 4](http://trilinos.org/docs/dev/packages/tpetra/doc/html/Tpetra_Lesson04.html): Learn different ways to construct a Tpetra sparse matrix.
    * [Lesson 5](http://trilinos.org/docs/dev/packages/tpetra/doc/html/Tpetra_Lesson05.html): Learn how to migrate data in a Tpetra object between two different parallel data distributions.
    * [Advanced exercise](Tpetra_Exercises_Advanced_CrsMatrix_ExplicitTranspose): Learn how to compute the explicit transpose of a sparse matrix.

1. **Learn how to solve linear systems using the [Belos](https://trilinos.github.io/belos.html) package of iterative linear solvers, and the [Ifpack2](https://trilinos.github.io/ifpack2.html) package of preconditioners**

    * [Create an Ifpack2 preconditioner](Ifpack2CreatePreconditioner)
    * [TODO: Update for Trilinos 12.0 and later: Solve a linear system using Belos and Ifpack2](Tpetra_Belos_CreateSolver)

## Examples illustrating the Epetra-based solver stack ##

### Create and use Epetra dense and sparse linear algebra objects ###
  * [Lesson 1](EpetraLesson01): "Hello world!"  Learn different ways to initialize MPI (or not) and pass an MPI communicator to Epetra.
  * [Lesson 2](EpetraLesson02): Learn how to make an Epetra vector, given a communicator from Lesson 1.
  * [Lesson 3](EpetraLesson03): Learn how to implement a simple numerical algorithm (the power method) using Epetra sparse matrices and vectors.
  * [Lesson 4](EpetraLesson04): Learn different ways to construct an Epetra sparse matrix.
  * [Lesson 5](EpetraLesson05): Learn how to migrate data in an Epetra object between two different parallel data distributions.

### Generate test linear systems using the [Galeri](https://trilinos.github.io/galeri.html) package ###

  * [Generate a matrix, discretized 2D Laplacian on a Cartesian grid.](GaleriLinearSystem)
  * Try generating matrices for some different operators.  The list of supported operators is [here](http://trilinos.org/docs/dev/packages/galeri/doc/html/gl_GalleryCrsMatrix.html).

### Create an algebraic preconditioner using the [Ifpack](https://trilinos.github.io/ifpack.html) package ###

  * [Create a preconditioner using the Ifpack preconditioner factory.](IfpackFactory)
  * Try generating different preconditioners:
    * The preconditioners supported in the factory interface are: "IC", "ICT", "ILU", "ILUT", and "Amesos".
    * The list of supported parameters for the factory is [here](http://trilinos.org/docs/dev/packages/ifpack/doc/html/index.html#ifp_params).

### Solve a linear system using Amesos ###

The [Amesos](https://trilinos.github.io/amesos.html) package
implements direct linear solvers.  It wraps provides one native sparse direct solver called KLU and provides access to other community sparse direct solvers such as [SuperLU](http://crd-legacy.lbl.gov/~xiaoye/SuperLU/).  Amesos accepts Epetra data objects like any Trilinos solver.

**[Solve a linear system using Amesos with SuperLU](AmesosSuperLU)**

### Solve a linear system using AztecOO ###

The [AztecOO](https://trilinos.github.io/aztecoo.html) package
implements iterative linear solvers.  It wraps an earlier library
which provided its own linear algebra implementation.  !AztecOO can
also work with Epetra matrices and vectors, and any preconditioner
that implements `Epetra_Operator`.  The latter includes Ifpack
preconditioners.

  * [Solve a linear system using Ifpack and AztecOO](IfpackAztecOO)

### Solve a linear system using ML and AztecOO ###

The [ML](https://trilinos.github.io/ml.html) package implements
multilevel solvers, including algebraic multigrid.  You may use ML's
solvers as preconditioners if you like; this is the way most of our
users use ML.  The following examples show how to do this with the
iterative linear solvers provided by the
[AztecOO](https://trilinos.github.io/aztecoo.html) package.

  * [Use ML as a black-box preconditioner with AztecOO](MLAztecOO)
  * [Use ML as a preconditioner with AztecOO, but set some multigrid options](MLAztecOO2)

### Solve a linear system using Belos ###

The [Belos](https://trilinos.github.io/belos.html) package
implements iterative linear solvers.  Unlike AztecOO, Belos can work
with just about any linear algebra implementation.  Belos also
provides block solvers and other algorithmic optimizations, like
subspace recycling.  Once you learn how to use Belos with Epetra
objects, it is easy to learn how to use Belos with Tpetra or other
linear algebra implementations.

  * [Solve a linear system using Ifpack and Belos](IfpackBelos2)

### Solve a nonlinear system using NOX ###

The [NOX](https://trilinos.github.io/nox.html) package implements iterative nonlinear solvers.

  * [Example 1: Newton's method](NOXNewton)
  * [Example 2: Newton's method](NOXNewton2)

### Solve eigenvalue problems using Anasazi ###

The [Anasazi](https://trilinos.github.io/anasazi.html) package
implements several different iterative solvers for both standard (A x
= \lambda x) and generalized (K x = \lambda M x) eigenvalue problems.
The first two examples show the simple use case of finding a few of
the eigenvalues of largest magnitude:

  * [Compute the largest eigenpairs of an eigenvalue problem using block Davidson.](AnasaziBlockDavidson)
  * [Compute the largest eigenpairs of an eigenvalue problem using LOBPCG.](AnasaziLOBPCG)

The next two examples show how to use inverse iteration with Block
Krylov-Schur to find a few of the eigenvalues of smallest magnitude.
You may use just about any linear solver for inverse iteration.  The
following examples illustrate this for two different Trilinos linear
solvers.

  * [Inverse iteration using the KLU sparse direct solver through Amesos.](AnasaziBlockKrylovSchurEpetraExGenAmesos)
  * [Inverse iteration using an AztecOO iterative linear solver with an Ifpack preconditioner.](AnasaziBlockKrylovSchurEpetraExGenAztecOO)

### Zoltan tutorial ###

The Zoltan developers generously contributed a [hands-on tutorial](ZoltanHandsOnTutorial) of their own.

## Examples illustrating other packages ##

1. **[PyTrilinos](https://trilinos.github.io/pytrilinos.html) tutorial materials.**

    * [PyTrilinos tutorial slides](http://trilinos.org/oldsite/packages/pytrilinos/PyTrilinosTutorial.pdf)
    * [WebTrilinos for Python](https://www.users.csbsju.edu/trilinos/WebTrilinosMPI/python/index.html)
    * [Solve a simple 2D Laplace problem using PyTrilinos](PyTrilinosExample)
1. **Learn how to use utilities in the [Teuchos](https://trilinos.github.io/teuchos.html) package.**

    * **Basic Support Tools**
      * [Build a parameter list (used to pass parameters to all Trilinos packages).](TeuchosPL)
      * [Build a reference-counted pointer (used to eliminate memory leak issues in most Trilinos packages).](TeuchosRCP)
      * [Build a command-line parser (tool for changing runtime behavior of program, providing documentation for options).](TeuchosCLP) [[unhighlighted](TeuchosCLP_unhighlighted)]
      * [Build a time monitor (tool for timing individual methods or operations in a program).](TeuchosTime)
    * **Template Support Tools**
      * [Create a templated BLAS wrapper.](TeuchosBLAS)
      * [Create a templated LAPACK wrapper.](TeuchosLAPACK)
      * [Create a templated serial, dense matrix.](TeuchosSDM)

## Other examples ##

Some examples don't work with the web tutorial, since they read from files.  You can try them out by downloading Trilinos and looking in the examples in the source tree.  For example, the [Intrepid](https://trilinos.github.io/intrepid.html) discretizations package has examples in the `packages/trilinoscouplings/examples/scaling/` directory.  The following might be of interest:
  * example\_CurlLSFEM.cpp: driver for solving div-curl first order system in 3D with tangential boundary condition using curl-conforming elements
  * example\_DivLSFEM.cpp: driver for the same system with normal boundary condition and div-conforming elements
  * example\_Poisson.cpp: solving the Poisson equation using a Galerkin finite element method

## Learning more: ##

  * [Past Trilinos Events](https://trilinos.github.io/events.html)  
  * [Mail lists](https://trilinos.github.io/mail_lists.html)