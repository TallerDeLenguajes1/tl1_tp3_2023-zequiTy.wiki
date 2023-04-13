


## Memoria dinámica:

1. Podemos modificarla en tiempo de ejecución
2. No consume la misma cantidad de espacio de memoria durante su ejecución
3. debemos devolverla obligadamente llamando a la función free()
4. Nos permite con un solo puntero asignar dinámica todo un arreglo y su manejo es a través de la aritmética de punteros 
5. La memoria que se asigna proviene del heap

## Memoria estática:

1. No podemos modificarla en tiempo de ejecución, sino que tenemos que definir el tamaño con anterioridad
2. consume la misma cantidad de espacio de memoria durante su ejecucion
3. No es necesario devolver la memoria, ya que esta proviene del stack
4. Le asignamos memoria estática a través de corchetes `n_tipo arreglo[tamaño];` y su manejo es a través de los indicies por ejemplo con i entero, `n_tipo arreglo[i];`
5. La memoria proviene del stack


### ¿Cual es mas conveniente?

  La conveniencia de uno u otro varia de acuerdo al conocimiento previo del tamaño de un arreglo o si su conocimiento se da en la ejecución del programa, si es así es conveniente una asignación dinámica de memoria.