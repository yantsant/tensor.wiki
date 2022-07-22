# Creation Tensor
For example we have basis handler:

`auto basis = shared_handler_basis<double, 3>(matrix_base<double, 3>(matrix_generator::generate_rand_ort<double, DIM>()));`

and some matrix of components:

`auto comp = matrix_base<double, 3>(MATRIXINITTYPE::INDENT)`

so we can compose them to create an object of Tensor:

`auto t = Tensor<double, DIM>(comp0, basis);`

# Creation binded Tensors
For example we have basis handler:

`auto basis = shared_handler_basis<double, 3>(matrix_base<double, 3>(matrix_generator::generate_rand_ort<double, DIM>()));`

and some matrix of components:

`auto comp0 = matrix_base<double, 3>(MATRIXINITTYPE::INDENT)`
`auto comp1 = matrix_base<double, 3>(MATRIXINITTYPE::INDENT)`

and related objects of Tensor:

`auto t0 = Tensor<double, DIM>(comp0, basis);`
`auto t1 = Tensor<double, DIM>(comp1, basis);`

These tensors (`t0` and `t1`) will be binded to the one basis `basis`. If we change basis components through method `basis.as_matrix()` objects `t0` and `t1` will be changed.
