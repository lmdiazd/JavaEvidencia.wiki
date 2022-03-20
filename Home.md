Bienvenidos al wiki de Sistema de Citas!

## Acerca de

La aplicación ayudara a tener un control de citas en consultorios y poder crear una relacion entre doctor y paciente.

## Proyecto

- UML 

![image](https://user-images.githubusercontent.com/13636694/159190096-8365d54e-2076-4cf7-8cce-fa13e31cc5c3.png)

 -  Clase Paciente: Contiene la abstracion del paciente y metodos.
    * darDeAlta(): Guarda la informacion ingresada del paciente, generandole un identificador unico.
 -  Clase Doctor: Contiene la abstracion del doctor y metodos.
    * darDeAlta(): Guarda la inforamcion ingresada del doctor, generandole un identificador unico.
 -  Clase Cita: Contiene la abstracion del cita y metodos.
    * crearCita(): Crea una nueva cita relacionando paciente-doctor, genera un identificador unico.
    * eliminarCita(): Elimina una cita en base a su ID.
    * actualizarCita(): Permite actualizar los datos de una cita existente.
 -  Clase Usuario: Contiene la abstracion del usuario y metodos.
    * validarAcceso(): Valida que el usuario y password ingresado son validos y permite el acceso a usuarios.

## Guías:
 - Generar FAT JAR:
   * Paso 1: Abre el proyecto en ItelliJ IDEA
   * Pase 2: Ir a configuracion del proyecto

     ![image](https://user-images.githubusercontent.com/13636694/159190303-8c6f081d-f50a-44f2-83bf-28e74e476bbd.png)
   * Paso 3: Agregar un artifact del tipo JAR.
     
     ![image](https://user-images.githubusercontent.com/13636694/159190322-ec10f5e5-c89b-4844-aa2b-11bcbbe9d9ef.png)

   * Paso 4: Agregar el manifest que se encuentra en el proyecto:

     ![image](https://user-images.githubusercontent.com/13636694/159190339-c1796a6f-6fb0-48fb-b267-932f29d103c9.png)

   * Paso 5: Agrega un Module Output y aplica los cambios.

     ![image](https://user-images.githubusercontent.com/13636694/159190369-c29de723-c871-405c-b635-581b95530849.png)

   * Paso 6: Construye el artifact

     ![image](https://user-images.githubusercontent.com/13636694/159190396-126eca2f-40cb-4095-8db6-062606ad6b77.png)

     ![image](https://user-images.githubusercontent.com/13636694/159190412-fca3b9f6-6b68-4174-92c5-fff1a1f0f155.png)

   * Paso 7: Ejecuta el ejecutable con el comando `java -jar sistema_citas.jar`

     ![image](https://user-images.githubusercontent.com/13636694/159190455-2ea0752a-e5dd-4d58-9a56-ad5b00a1755d.png)








