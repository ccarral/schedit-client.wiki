Es necesario estar familiarizado con los términos utilizados a lo largo de este manual:

**Instancia sched.it**: Se refiere a una serie de archivos fuente estáticos (.js, .html y .css) disponibles en un servidor de archivos estáticos, bajo una URL conocida.

**Plantilla**: Se refiere a un archivo separado por comas, con un formato específico, interpretable por la instancia `sched.it` y accesible a través de una URL conocida.

**Pool**: Se refiere a una lista de cursos bajo el mismo identificador de materia, disponible dentro de una misma plantilla. E.j, la materia de "Cálculo I" con clave "L2987" puede ser impartido por varios profesores en distintos horarios, pero todos los cursos pertenecen al mismo _pool_.

**Materias libres**: Se refiere a las __materias__ que el usuario tiene contempladas como candidatas para inscribir en un ciclo escolar, pero __no__ tiene alguna preferencia sobre algun grupo en específico. E.j, Juan busca inscribir la materia de "Cálculo I" este semestre, pero no tiene alguna preferencia en particular en cuanto a quién la imparte o el horario de la clase.  

**Grupos anclados**: Se refiere a los __grupos__ específicos que el usuario desea inscribir por alguna razón en particular. E.j, Juan busca inscribir la materia "Cálculo I" con el profesor "Osorio" porque le gusta la forma en la que imparte su clase.

**Num. de materias a inscribir**: Dado un número __M__ de materias libres seleccionadas y un número __G__ de grupos anclados seleccionados el número de materias inscribir __N__ será como máximo __M+G__ y como mínimo __G__. Expresado de manera matemática, siempre se cumple que  
__G <= N <= M + G__