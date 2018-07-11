## Queries

***

1. Todas las funciones que invocan a un objeto de la BD, tiene que retornar un promise, ya que se usa la libretia **pgpromise**. A continuación se muestra qué cosas no hacer (en rojo) y las cosas que sí deben hacer (verde).

![](https://github.com/softhysoftware/smiledu/blob/master/img/img11.jpg)

* **1. (ROJO)** Poner su string con comillas inversas y si quieren referenciar variables usar ${miVariable}, no romper la cadena y concatenar con **+**. Ojo: Si van a pasar parámetros usar `dbp.any(sql, [parametro1, parametro2])`

* **2. (ROJO)** Poner su CASE WHEN en una sola línea siempre y cuando sea corto.
* **3. (ROJO)** En el caso que el CASE WHEN sea amplio, ponerlo en múltiples líneas y poner el END exactamente en la misma línea vertical que el CASE.