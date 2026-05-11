# Ejercicio 1 - Diagrama de Casos de Uso: Plataforma de Cursos Online

## 1. Identificación de Actores del Sistema

- **Estudiante**: Usuario interesado en adquirir y consumir contenido educativo.
- **Profesor**: Usuario encargado de la creación y mantenimiento del contenido de los cursos.
- **Administrador**: Usuario con privilegios elevados para la gestión de la plataforma.
- **Banco (Actor Externo)**: Entidad encargada de validar y procesar las transacciones financieras.

## 2. Rol de cada Actor

- **Estudiante**: Su rol es el de cliente. Interactúa con la plataforma para buscar formación, registrarse y realizar el pago de los cursos.
- **Profesor**: Su rol es el de creador de contenido. Es el responsable de subir nuevos cursos y mantener actualizado el material didáctico.
- **Administrador**: Su rol es de gestión y supervisión. Controla el acceso de los usuarios y verifica que los flujos de pago se registren correctamente.
- **Banco**: Su rol es de proveedor de servicios financieros. Confirma al sistema si el pago ha sido exitoso para permitir el acceso al estudiante.

## 3. Identificación de Casos de Uso

- Registrarse en la plataforma.
- Iniciar sesión.
- Consultar catálogo de cursos.
- Comprar curso online.
- Publicar nuevos cursos.
- Actualizar contenido de las clases.
- Gestionar usuarios.
- Revisar pagos realizados.
- Confirmar transacción (Interacción con el banco).

## 4. Relación de Actores con sus Funciones

- **Estudiante**: Registrarse, Iniciar sesión, Consultar catálogo, Comprar curso.
- **Profesor**: Publicar nuevos cursos, Actualizar contenido.
- **Administrador**: Gestionar usuarios, Revisar pagos.
- **Banco**: Confirmar transacción (asociado a la compra del curso).

## 5. Diseño del Diagrama de Casos de Uso

```mermaid
useCaseDiagram
    actor "Estudiante" as E
    actor "Profesor" as P
    actor "Administrador" as A
    actor "Banco" as B <<external>>

    package "Plataforma de Cursos Online" {
        usecase "Registrarse" as UC1
        usecase "Iniciar sesión" as UC2
        usecase "Consultar catálogo" as UC3
        usecase "Comprar curso" as UC4
        usecase "Publicar curso" as UC5
        usecase "Actualizar contenido" as UC6
        usecase "Gestionar usuarios" as UC7
        usecase "Revisar pagos" as UC8
        usecase "Confirmar transacción" as UC9
    }

    E --> UC1
    E --> UC2
    E --> UC3
    E --> UC4
    
    P --> UC5
    P --> UC6
    
    A --> UC7
    A --> UC8
    
    UC4 ..> UC9 : <<include>>
    UC9 -- B
```
