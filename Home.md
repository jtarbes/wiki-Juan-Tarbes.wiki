### Procedimiento Almacenado en Informix
***
CREATE PROCEDURE bub:prueba_actividad(par smallint)

    RETURNING smallint as codact, smallint as codtar, char(30) as desact;
    
    DEFINE codact smallint;
    DEFINE codtar smallint;
    DEFINE desact char(30);
    
    FOREACH
       SELECT  
          cod_actividad,
          cod_tarea,
          des_actividad
       INTO codact, codtar, desact
       FROM bub:actividad
       WHERE cod_actividad = par
    
       RETURN codact, codtar, desact WITH RESUME;

    END FOREACH;
END PROCEDURE;