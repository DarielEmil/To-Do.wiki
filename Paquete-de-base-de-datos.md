
### :file_folder:Paquete de base de datos  

#### conexiónDB.java

Método `conexion()` sirve para abrir una conexión con la base de datos de `SQLite`, en caso de algún problema arroja una excepción.
```
    public Connection conexion(){
        Connection cn = null;
        try{
            cn = DriverManager.getConnection("jdbc:sqlite:ToDoDB");
        }
        catch(SQLException e){
            System.out.println("Hubo algun error: %s".formatted(e));
        }
        return cn;
    };
```
Método `cerrar()` sirve para cerrar la conexión de la base de datos, en caso de error lo maneja con una excepción.
```
    public void cerrar(){
        conexionDB cnx = new conexionDB();
        try{
            cnx.conexion().close();
        }catch(SQLException e){
                System.out.println("Error al cerrar la conexion: %s".formatted(e));            
            }
       }
```
#### loginDB.java
> Se crea un objeto `cnx` instanciando a la clase conexionDB 

Método `loginU()` valida los usuarios en la base de datos, recibe dos parámetros `usuario` y `clave` para buscar mediante una instrucción DML si existen esos usuarios en caso de no haberlo maneja la excepción y finalmente cierra la conexión. 
> Se ejecuta el método de `cerrar()` en caso de haber una conexión previamente abierta.
```
  public int loginU(String usuario, String clave){
        cnx.cerrar();
        String SQL = "SELECT ID FROM usuario WHERE nombreUsuario = '%s' AND clave = '%s' ".formatted(usuario, clave);
        Connection cn = cnx.conexion();
        try{ 
            Statement st = cn.createStatement();
            ResultSet rs = st.executeQuery(SQL);
            if (rs.getInt(1) >= 1){
                return rs.getInt(1);
            };
            cn.close();
        }catch(SQLException e){
            System.out.println("Error al ingresarse %s".formatted(e));
            return 0;
        }finally{
            try{
                cn.close();
            }catch(SQLException e){
                System.out.println("Error al cerrar la conexion: %s".formatted(e));
            }
        }
        
        return 0;
    };
```
Método `loginA()` valida a los administradores en la base de datos, recibe dos parámetros `usuario` y `clave` para buscar mediante una instrucción DML si existen esos administradores en caso de no haberlo maneja la excepción y finalmente cierra la conexión. 
```
     public int loginA(String usuario, String clave){
        cnx.cerrar();
        String SQL = "SELECT ID FROM adminUser WHERE adminName = '%s' AND clave = '%s' ".formatted(usuario, clave);
        Connection cn = cnx.conexion();
        try{ 
            Statement st = cn.createStatement();
            ResultSet rs = st.executeQuery(SQL);
            if (rs.getInt(1) >= 1){
                return rs.getInt(1);
            };
            cn.close();
        }catch(SQLException e){
            System.out.println("Error al ingresarse %s".formatted(e));
            return 0;
        }finally{
            try{
                cn.close();
            }catch(SQLException e){
                System.out.println("Error al cerrar la conexion: %s".formatted(e));
            }
        }
        
        return 0;
    };
```
