
# :file_folder:Paquete de base de datos  

### :label:conexiónDB.java

Método `conexion()` sirve para abrir una conexión con la base de datos de `SQLite`, en caso de algún problema arroja una excepción.
```Java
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
```Java
    public void cerrar(){
        conexionDB cnx = new conexionDB();
        try{
            cnx.conexion().close();
        }catch(SQLException e){
                System.out.println("Error al cerrar la conexion: %s".formatted(e));            
            }
       }
```
### :label:loginDB.java
> Se crea un objeto `cnx` instanciando a la clase `conexionDB`

Método `loginU()` valida los usuarios en la base de datos, recibe dos parámetros `usuario` y `clave` para buscar mediante una instrucción DML si existen esos usuarios en caso de no haberlo maneja la excepción y finalmente cierra la conexión. 
> Se ejecuta el método de `cerrar()` en caso de haber una conexión previamente abierta.
```Java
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
```Java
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
### :label:CRUD_To_Do.java
> Se crea un objeto `cnx` y se instancia a la clase `conexionDB()`

Método `agregarU()` ejecuta la instrucción de DML para agregar tareas, recibe como parámetros `id`, `tarea`, `fechaInicio`, `fechaFinal`, el parámetro **tarea** es el nombre de la tarea para agregar y las fechas para ingresar el tiempo de **inicio** y **finalización**, el parámetro **id** es para identificar a cual usuario pertenece la tarea, en caso de haber un error se manejan con las excepciones y finalmente se cierra la transacción.

> Los JOptionPane le informan al usuario el estado de sus transacciones. 
```Java
    public void agregarU(int id, String tarea, String fechaInicio, String fechaFinal){
        Connection cn = cnx.conexion();
        String SQL = "INSERT INTO tareas(IDUsuario, nombreTarea, fechaCreacion,fechaFinalizacion)"
                + " VALUES (%s, '%s', '%s', '%s')".formatted(id, tarea, fechaInicio, fechaFinal);
        try{
            if (id >=1){
                PreparedStatement st = cn.prepareStatement(SQL);
                st.executeUpdate();
        }
        }catch(SQLException e){
            if (e.getErrorCode() == 19){
                JOptionPane.showMessageDialog( null,"Tiene otra tarea con ese nombre, cambie el nombre de la tarea o elimine la anterior.");
                System.out.println("Tiene otra tarea con ese nombre, cambie el nombre de la tarea o elimine la anterior.");
            }else{
                System.out.println("Hubo un problema al ingresar los datos: %s".formatted(e));
            };
        }
        cnx.cerrar();
    };
```

Método `eliminar()` este método elimina las tareas seleccionadas por el usuario, en caso de que se ejecute correctamente se produce un `JOptionPane`, en caso contrario se maneja una excepción.
> :exclamation: Solo se eliminan si se selecciona el nombre de la tarea, no funciona si se selecciona la fecha de inicio y final
```Java
    public void eliminarU(int id, String tarea){
        cnx.cerrar();
        Connection cn = cnx.conexion();
        String SQL = "DELETE FROM tareas WHERE IDUsuario = %s AND nombreTarea = '%s'".formatted(id, tarea);
        try{
            PreparedStatement st = cn.prepareStatement(SQL);
            int status = st.executeUpdate();
            JOptionPane.showMessageDialog( null,"Se eliminó correctamente ");
        }catch(SQLException e){
            JOptionPane.showMessageDialog( null,"No existen mas filas para eliminar");
            System.out.println("Hubo un problema en actualizar los datos: %s".formatted(e));
            
        }
    };
``` 
Método `completado()` recibe como parámetros el `id` y `tarea`, eliminando la tarea en la cual se coincida el nombre y el id. 
```Java
        public void completado(int id, String tarea){
        cnx.cerrar();
        Connection cn = cnx.conexion();
        String SQL = "DELETE FROM tareas WHERE IDUsuario = %s AND nombreTarea = '%s'".formatted(id, tarea);
        try{
            PreparedStatement st = cn.prepareStatement(SQL);
            int status = st.executeUpdate();
            JOptionPane.showMessageDialog( null,"Felicidades! Ha completado exitosamente su tarea :D");
        }catch(SQLException e){
            JOptionPane.showMessageDialog( null,"Hubo un problema en completar la tarea");
            System.out.println("Hubo un problema en completar la peticion %s".formatted(e));
            
        }
    };
```
Método `actualizarU()` recibe como parámetros `id`, `tareaCambio`, `tareaAnterior` en la cual busca una tarea seleccionada por el usuario y la cambia por una nueva, en caso de un error lo maneja con una excepción y si se ejecuta correctamente le muestra al usuario un `JOptionPane`.
```Java
    public void actualizarU(int id, String tareaCambio, String tareaAnterior){
        cnx.cerrar();
        Connection cn = cnx.conexion();
        String SQL = "UPDATE tareas SET nombreTarea = '%s' WHERE IDUsuario = %s AND nombreTarea = '%s' ".formatted(tareaCambio, id, tareaAnterior);
        try{
            PreparedStatement st = cn.prepareStatement(SQL);
            int status = st.executeUpdate();
            JOptionPane.showMessageDialog( null,"Se actualizó correctamente ");
            
        }catch (SQLException e){
            System.out.println("Hubo un problema al actualizar: %s".formatted(e));
        };
    };
    
```
### :man_technologist:**Métodos de administrador**

> #### :red_circle:Consisten exactamente igual que los anteriores con la diferencia de que los cambios se aplican a los usuarios

Método de `agregarA()`
```Java
        public void agregarA(int id, String nombreUsuario, String clave, String correo){
        Connection cn = cnx.conexion();
        String SQL = "INSERT INTO usuario(nombreUsuario, clave, correo)"
                + " VALUES ('%s', '%s', '%s')".formatted(nombreUsuario,clave, correo );
        try{
            if (id >=1){
                PreparedStatement st = cn.prepareStatement(SQL);
                st.executeUpdate();
        }
        }catch(SQLException e){
            if (e.getErrorCode() == 19){
                JOptionPane.showMessageDialog( null,"Tiene otra tarea con ese nombre, cambie el nombre de la tarea o elimine la anterior.");
                System.out.println("Tiene otra tarea con ese nombre, cambie el nombre de la tarea o elimine la anterior.");
            }else{
                System.out.println("Hubo un problema al ingresar los datos: %s".formatted(e));
            };
        }
        cnx.cerrar();
    };
```
Método de `eliminarA()`
```Java
  public void eliminarA(int id){
        cnx.cerrar();
        Connection cn = cnx.conexion();
        String SQLUser = "DELETE FROM usuario WHERE ID = %s;".formatted(id);
        String SQLTarea ="DELETE FROM tareas WHERE IDUsuario = %s;".formatted(id);
        try{
            PreparedStatement st = cn.prepareStatement(SQLUser);
            int status = st.executeUpdate();
            JOptionPane.showMessageDialog( null,"Se eliminó correctamente ");
        }catch(SQLException e){
            JOptionPane.showMessageDialog( null,"No existen mas filas para eliminar");
            System.out.println("Hubo un problema en actualizar los datos: %s".formatted(e));
        }
        try{
            PreparedStatement st = cn.prepareStatement(SQLTarea);
            int status = st.executeUpdate();
            JOptionPane.showMessageDialog( null,"Se eliminó correctamente ");
        }catch(SQLException e){
            System.out.println("Hubo un problema en actualizar los datos: %s".formatted(e));
        }
    };
```
Método de `actualizarA()`
```Java
    public void actualizarA(int id, String nombreUsuario){
        cnx.cerrar();
        Connection cn = cnx.conexion();
        String SQL = "UPDATE usuario SET nombreUsuario = '%s' WHERE ID = %s".formatted(nombreUsuario, id);
        try{
            PreparedStatement st = cn.prepareStatement(SQL);
            int status = st.executeUpdate();
            JOptionPane.showMessageDialog( null,"Se actualizó correctamente ");
            
        }catch (SQLException e){
            System.out.println("Hubo un problema al actualizar: %s".formatted(e));
        };
    };
```