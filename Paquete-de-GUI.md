# :file_folder: GUI

### :label: Log.java

> Se importan del paquete `database` las clases `loginDB` y `conexionDB`,
luego se instancian objetos de estas clases `log` y `cnx`, se crea una variable estática `ID` para mantener su información

Método privado void `btnentrarActionPerformed()` tiene como función capturar la información del usuario y validar si existe o no con el método de `loginU()`, en caso de se errónea mostrara un `JOptionPane` diciendo que su usuario o contraseña no son correctas.
> `this.dispose()` Sirve para poder salir del frame actual
```Java
    private void btnentrarActionPerformed(java.awt.event.ActionEvent evt) {
        ID = log.loginU(txtusuario.getText(), pwsdcontra.getText());
        if (ID >= 1){    
            Menu newframe = new Menu();
            newframe.setVisible(true);
            this.dispose();    
        }else{
            JOptionPane.showConfirmDialog(rootPane,"El correo o la contraseña es incorrecta", "login",JOptionPane.PLAIN_MESSAGE);
        }
        cnx.cerrar(); 
    }
```


Método privado void `btnAdminActionPerformed()` su función desplegarse a otro frame con otras informaciones. 
> :orange_circle: `newframe` es un nombre constante de los objetos para cambiar entre frames
```Java
    private void btnAdminActionPerformed(java.awt.event.ActionEvent evt) {
        LoginAdmin newframe = new LoginAdmin();
        newframe.setVisible(true);
        this.dispose();
    }
```
### :label: Menu.java

> Se importan del paquete `database` la clase conexionDB, instanciando un objeto `cn`

Método privado void `btncerrarsActionPerformed()` tiene como única función cerrar sesión y volver al frame `log.java` .
```Java
    private void btncerrarsActionPerformed(java.awt.event.ActionEvent evt) {
        Log newframe = new Log();
        newframe.setVisible(true);
        this.dispose();
    }
```
Método privado void `btnayudaActionPerformed()` tiene como única función cerrar el frame actual y mostrar el frame de ayuda.
```Java
    private void btnayudaActionPerformed(java.awt.event.ActionEvent evt) {
        ayuda1 newframe = new ayuda1();
        newframe.setVisible(true);
        this.dispose();
    }
```
Método privado void `btnsalirActionPerformed()` tiene como función cerrar el frame actual.
```Java
    private void btnsalirActionPerformed(
        this.dispose();
    }
```
Método privado void `btniniciarActionPerformed` tiene como función cerrar el frame actual y abrir el frame de `dentroApp.java`.
```Java
    private void btniniciarActionPerformed(java.awt.event.ActionEvent evt) {
        DentroApp newframe = new DentroApp();
        newframe.setVisible(true);
        this.dispose();
```
Método privado void `btnacercadeActionPerformed()` tiene como funcion mostrar el acerca de frame. 
```Java
    private void btnacercadeActionPerformed(java.awt.event.ActionEvent evt) {
        JOptionPane.showMessageDialog( this,"Esta app tiene como objetivo el insentivar a las personas a la organización y preparación personal dentro de una empresa,\n" +
"Esta misma cuenta con un listado donde cada persona integrada en ella puede agregar, actualiza y borrar\n" +
"tareas de una forma muy fácil y rápida, además de que cuenta con una segunda función donde se pueden adiministrar\n" +
"los usuarios que pueden interactuar con la app. \n\n\n Version 0.2");
    }
```
### :label: DentroApp.java

En este archivo se importan las siguientes `clases`
- conexionDB
- CRUD_To_Do
- Calendar
> Se importan también del paquete de SQL `ResultSet`, `Connection`, `Statement` y `SQLException`

> Se crean los siguientes objetos `ID`, `cnx`, `cursor` y las variables  de tipo entero `day` , `month` , `year`

Método privado void `btnaggActionPerformed()` inicialmente valida si los campos están llenos, en ese caso el objeto `cursor.agregarU()`, en caso de no estar llenos les muestra un `JOptionPane` que se debe llenar los campos.
```Java
    private void btnaggActionPerformed(java.awt.event.ActionEvent evt) {
        if (txtaggtarea2.getText().isEmpty() || txtfechainicio.getText().isEmpty() || txtfechafinal.getText().isEmpty()){
            JOptionPane.showMessageDialog( this,"Debe completar todos los campos");
        }else{
            cursor.agregarU(ID.ID, txtaggtarea2.getText(), txtfechainicio.getText(),txtfechafinal.getText());
            informacionTareas(ID.ID);        
        }
        
    }
```
Método privado void `btnactActionPerformed()` Es la acción que captura la información seleccionada en la tabla, almacenando su valor en la variable `fila`, `columna` y su valor en `date`, finalmente se ejecuta el objeto `cursor.actualizarU()`.
```Java
    private void btnactActionPerformed(java.awt.event.ActionEvent evt) {
        try{
            int fila = this.tblista1.getSelectedRow();
            int columna = this.tblista1.getSelectedColumn();
            String data = String.valueOf(this.tblista1.getValueAt(fila, columna));
            cursor.actualizarU(ID.ID, txtaggtarea2.getText(),data);
            informacionTareas(ID.ID);
        }catch (Exception e){
            JOptionPane.showMessageDialog( this,"Favor seleccionar un campo");
        };

    }
```

Método privado void `jButton1ActionPerformed()` sirve para desplazarle al frame de `Menu.java`.
```Java
    private void jButton1ActionPerformed(java.awt.event.ActionEvent evt) {
        Menu newframe = new Menu();
        newframe.setVisible(true);
        this.dispose();
    }
```
Método privado void `btnborrActionPerformed()` su funcionalidad es eliminar las tareas seleccionadas al igual que el de actualizar hace uso de las variables `fila`, `columna` y `data` y luego ejecuta el objeto `cursor.eliminar()`.
```Java
    private void btnborrActionPerformed(java.awt.event.ActionEvent evt) {
        try{
            int fila = this.tblista1.getSelectedRow();
            int columna = this.tblista1.getSelectedColumn();
            String data = String.valueOf(this.tblista1.getValueAt(fila, columna));
            cursor.eliminarU(ID.ID, data);
            informacionTareas(ID.ID);   
        }catch(Exception e){
            JOptionPane.showMessageDialog( this,"Favor seleccionar un campo para eliminar");
        }
    }
```
Método privado void `btncompActionPerformed` consiste en completar las tareas seleccionadas al igual que los métodos anteriores hace uso de las variables `fila`, `columna` y `data` y luego ejecuta el objeto `cursor.completado()`.
```Java
 private void btncompActionPerformed(java.awt.event.ActionEvent evt) {
        try{
            int fila = this.tblista1.getSelectedRow();
            int columna = this.tblista1.getSelectedColumn();
            String data = String.valueOf(this.tblista1.getValueAt(fila, columna));
            cursor.completado(ID.ID, data);
            informacionTareas(ID.ID);   
        }catch(Exception e){
            JOptionPane.showMessageDialog( this,"Favor seleccionar una fila que haya completado");
        }   
    }
```
Método privado void `txtfechainicioMouseClicked()` muestra el calendario del input de inicio. 
```Java
  private void txtfechainicioMouseClicked(java.awt.event.MouseEvent evt) {
        jPanel2.setVisible(true);
        jCalendar1.setVisible(true);
        jButton2.setVisible(true);
    }
```
Método privado void `txtfechafinalMouseClicked()` muestra el calendario del input de finalización. 
```Java
  private void txtfechafinalMouseClicked(java.awt.event.MouseEvent evt) {//GEN-FIRST:event_txtfechafinalMouseClicked
        jPanel2.setVisible(true);
        jCalendar1.setVisible(true);
        jButton3.setVisible(true);

    }
```

Método privado void `jButton2ActionPerformed()` Esta es la acción del calendario que permite seleccionar y enviar la información a `txtField` de la tarea de inicio, obteniendo la fecha en las variables `day`, `month` y `year`, luego enviarlas al `txtfechainicio` y finalmente ocultando la el calendario.
```java
    private void jButton2ActionPerformed(java.awt.event.ActionEvent evt) {
        // TODO add your handling code here:
        day = jCalendar1.getCalendar().get(Calendar.MARCH);
        month = jCalendar1.getCalendar().get(Calendar.DAY_OF_MONTH);
        year = jCalendar1.getCalendar().get(Calendar.YEAR);
        txtfechainicio.setText("%s/%s/%s".formatted(day,month,year));
        jPanel2.setVisible(false);
        jCalendar1.setVisible(false);
        jButton2.setVisible(false);
    }
```
Método privado void `jButton2ActionPerformed()` Esta es la acción del calendario que permite seleccionar y enviar la información a `txtField` de la tarea de finalización, obteniendo la fecha en las variables `day`, `month` y `year`, luego enviarlas al `txtfechafinal` y finalmente ocultando la el calendario.
```Java
    private void jButton3ActionPerformed(java.awt.event.ActionEvent evt) {
        // TODO add your handling code here:
        day = jCalendar1.getCalendar().get(Calendar.MARCH);
        month = jCalendar1.getCalendar().get(Calendar.DAY_OF_MONTH);
        year = jCalendar1.getCalendar().get(Calendar.YEAR);
        txtfechafinal.setText("%s/%s/%s".formatted(day,month,year));
        jPanel2.setVisible(false);
        jCalendar1.setVisible(false);
        jButton2.setVisible(false);
    }
```
Método privado void `informacionTareas()` este método simplemente mostrara las tareas al usuario teniendo como parámetro su `ID`, el cual su argumento será la variable estática creada anteriormente `ID`, luego se ejecuta la instrucción de DML para luego agregar las columnas a la tabla, finalmente ejecutar la instrucción para obtener la información de la tabla de la base de datos. 
```Java
    private void informacionTareas(int ID){
        Connection cn = cnx.conexion();
        String SQL = "SELECT * FROM tareas WHERE IDUsuario = %s".formatted(ID);
        DefaultTableModel tabla = new DefaultTableModel();
        tabla.addColumn("Tarea");
        tabla.addColumn("fecha de inicio");
        tabla.addColumn("Fecha de finalizacion");
        tblista1.setModel(tabla);
        String data[] = new String[3];
        Statement st;
        try{
            st = (Statement) cn.createStatement();
            ResultSet rs =st.executeQuery(SQL);
            while (rs.next()){
                data[0] = rs.getString(2);
                data[1] = rs.getString(3);
                data[2] = rs.getString(4);
                tabla.addRow(data);
            }
            tblista1.setModel(tabla);
        }catch (SQLException e){
            JOptionPane.showMessageDialog(rootPane, "Error en la consulta SQL: %s".formatted(e));
        }
        cnx.cerrar();
    }
```
Método private void `limpiarCampos()` simplemente sirve para limpiar los campos de los fields. 
```Java
   private void limpiarCampos(){
        txtaggtarea2.setText("");
        txtfechainicio.setText("");
        txtfechafinal.setText("");
    }
    
```


### :label: Ayuda.java

Este consiste en 6 archivos `.java` los cuales contienen los frames de ayuda para el usuario todos tienen la misma función y código para desplazarse.
```Java
    private void jButton1ActionPerformed(java.awt.event.ActionEvent evt) {
        ayuda2 newframe = new ayuda2();
        newframe.setVisible(true);
        this.dispose();
    }
```

### :man_technologist: AdminApp.java

En este archivo se importan las siguientes `clases`
- conexionDB
- CRUD_To_Do
> Se importan también del paquete de SQL `ResultSet`, `Connection`, `Statement` y `SQLException`

> Se crean los siguientes objetos `ID`, `cnx`, `cursor`

Método privado void `btnayudaAminActionPerformed()` muestra el frame de ayuda para los administradores. 
```Java
    private void btnayudaAminActionPerformed(java.awt.event.ActionEvent evt) {
        // TODO add your handling code here:
        ayudaAdmin1 newframe = new ayudaAdmin1();
        newframe.setVisible(true);
        this.dispose();
    }
```

Método privado void `btnaggAdminActionPerformed()` sirve para agregar a los usuarios en caso de que los campos estén vacíos se le pide que llene todos los campos, si se llenan se ejecuta el objeto `cursor.AgregarA()`.
```Java
    private void btnaggAdminActionPerformed(java.awt.event.ActionEvent evt) {
        // TODO add your handling code here:
        if (txtnombreAdmin.getText().isEmpty() || txtcorreoAdmin.getText().isEmpty() || pwscontraAdmin.getText().isEmpty()){
            JOptionPane.showMessageDialog( this,"Debe completar todos los campos");
        }else{
            cursor.agregarA(ID.ID, txtnombreAdmin.getText(), pwscontraAdmin.getText(),txtcorreoAdmin.getText());
            informacionTareas();        
        }
    }
```

Método privado void `btnactAdminActionPerformed()` este método sirve para actualizar a los usuarios seleccionados por su ID, con las variables `fila`, `columna` y `data` se obtienen esos datos, y luego con el objeto `cursor.actualizarA()` se actualiza el nombre del usuario. 
> :yellow_circle: Solo funciona si se selecciona el `ID`
```Java
    private void btnactAdminActionPerformed(java.awt.event.ActionEvent evt) {
        try{
            int fila = this.jTable1.getSelectedRow();
            int columna = this.jTable1.getSelectedColumn();
            String data = String.valueOf(this.jTable1.getValueAt(fila, columna));
            cursor.actualizarA(Integer.parseInt(data), txtnombreAdmin.getText());
            informacionTareas();
        }catch (Exception e){
            JOptionPane.showMessageDialog( this,"Favor seleccionar el campo ID");
        };
    }
```
Método privado void `txtbuscarAdminActionPerformed()` su funcionalidad es llamar al método de listar a los usuarios.
```Java 
    private void txtbuscarAdminActionPerformed(java.awt.event.ActionEvent evt) {
        // TODO add your handling code here:
        if(txtbuscarAdmin.getText().isEmpty()){
            informacionTareas();
        }else{
            listar(txtbuscarAdmin.getText());
        }
        
    }
```
Metodo private void `informacionTareas()` sirve para listar a los usuarios que existan en una tabla, creando columnas con el método `.addColumn` y luego ejecutando la instrucción, en caso de error manejarlo con el `catch`
```Java
  private void informacionTareas(){
        Connection cn = cnx.conexion();
        String SQL = "SELECT * FROM usuario";
        DefaultTableModel tabla = new DefaultTableModel();
        tabla.addColumn("ID");
        tabla.addColumn("nombre");        
        tabla.addColumn("correo");
        jTable1.setModel(tabla);
        String data[] = new String[3];
        Statement st;
        try{    
            st = (Statement) cn.createStatement();
            ResultSet rs =st.executeQuery(SQL);
            while (rs.next()){      
                data[0] = rs.getString(1);
                data[1] = rs.getString(2);
                data[2] = rs.getString(4);
                tabla.addRow(data);
            }
            jTable1.setModel(tabla);
        }catch (SQLException e){
            JOptionPane.showMessageDialog(rootPane, "Error en la consulta SQL: %s".formatted(e));
        }
        cnx.cerrar();
    }
```
Metodo private void `listar()` tiene la misma estructura que el anterior método, tan solo que recibe un parámetro llamado `usuario` para poder listar al usuario o usuarios ingresados que tengan este mismo nombre de usuario.
```Java
       private void listar(String usuario){
        Connection cn = cnx.conexion();
        String SQL = "SELECT * FROM usuario WHERE nombreUsuario = '%s'".formatted(usuario);
        DefaultTableModel tabla = new DefaultTableModel();
        tabla.addColumn("ID");
        tabla.addColumn("nombre");        
        tabla.addColumn("correo");
        jTable1.setModel(tabla);
        String data[] = new String[3];
        Statement st;
        try{    
            st = (Statement) cn.createStatement();
            ResultSet rs =st.executeQuery(SQL);
            while (rs.next()){      
                data[0] = rs.getString(1);
                data[1] = rs.getString(2);
                data[2] = rs.getString(4);
                tabla.addRow(data);
            }
            jTable1.setModel(tabla);
        }catch (SQLException e){
            JOptionPane.showMessageDialog(rootPane, "Error en la consulta SQL: %s".formatted(e));
        }
        cnx.cerrar();
    }
```