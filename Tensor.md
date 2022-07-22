# Creation Tensor
For example we have basis handler:

`auto new_basis = shared_handler_basis<double, 3>(matrix_base<double, 3>(matrix_generator::generate_rand_ort<double, DIM>()));`

and some matrix of components:

`auto comp = matrix_base<double, 3>(MATRIXINITTYPE::INDENT)`

so we can compose them to create an object of Tensor:

`auto t0 = Tensor<double, DIM>(comp, new_basis);`
