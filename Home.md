# Funcionalidades

| Funcionalidad  | Descripción                                                                                                                                          | Autor                |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------|
| Login          | Esta funcionalidad permite a los usuarios iniciar sesión en la aplicación.                                                                           | Felipe Villalba      |
| Pages          | Esta funcionalidad permite la gestión de páginas en la aplicación.                                                                                    | Felipe Villalba      |
| Members        | Se evalúa la funcionalidad del módulo "Members", incluyendo creación, edición, eliminación y listado, así como búsqueda y filtrado de miembros.    | Juan Esteban Herrera |
| Tags           | Esta funcionalidad permite la gestión de etiquetas en la aplicación.                                                                                   | Leonardo Cardenas    |
| Posts          | Esta funcionalidad permite la creación, edición y gestión de publicaciones en la aplicación.                                                         | Víctor Duarte        |

## Escenarios de Prueba


| Escenario 1: [Publish a draft] | Escenario 2: [UnPublist a post] | Escenario 3: [List Posts (Drafts)] | Escenario 4: [List Posts (Scheduled)] | Escenario 5: [List Posts (Published)] |
|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|
|Given I navigate to Ghost Page Login | Given I navigate to Ghost Page Login | Given I navigate to Ghost Page Login | Given I navigate to Ghost Page Login | Given I navigate to Ghost Page Login|
|When I navigate to the draft section | When I navigate to the published section  | When I navigate to the draft section           | When I navigate to the scheduled section| When I navigate to the Published section           |
|Publish a Draft             | Unpublish a Post           | List Registers          | List Registers            | List Registers             |
|Then The draft was published            |Then The post was unpublished            |Then Validate List Registers             |Then Validate List Registers             |Then Validate List Registers            |
|Logout            | Logout            | Logout           | Logout          | Logout          |



| Escenario 6: Creación de un Member | Escenario 7: Edición de un member creado | Escenario 8: Eliminación de un member | Escenario 9: Filtrado para listar un member por tag | Escenario 10: Busqueda y eliminacion de un member |
|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|
| Given I navigate to Ghost Page and Login             | Given I navigate to Ghost Page and Login             | Given I navigate to Ghost Page and Login            | Given I navigate to Ghost Page and Login            | Given I navigate to Ghost Page and Login            |
| When I create a new member            | When I create a new member                         | When I create a new member             | When I create a new member with the Tag  “label1”          | When I create a new member            |
| When I log out  | When I edit the name and email of the created member            | When I delete the created member            | When I click the Filter button in the members page             | When I click on the search element in the members page             |
| When I log in and go to members           | When I go to the dashboard and go back to members            | When I go to the dashboard and go back to members             | When I filter with the Tag  “label1”           | When I type the name of the created member             |
| Then the new member is listed             | Then the edited member is listed            | Then the deleted member is not listed             | Then the new member is listed            | Then the member I searched is listed           |



| Escenario 11: Crear y eliminar una pagina | Escenario 12: Crear Editar una pagina | Escenario 13: Crear Editar Eliminar una pagina | Escenario 14: Crear Editar Agregar un Tag Eliminar una pagina | Escenario 15: Iniciar session credenciales incorrectas, correctas y cerrar sesion |
|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|
| - Given I navigate to page and sign in             | - Given I navigate to page and sign in             | - Given I navigate to page and sign in            | - Given I navigate to page and sign in             | - Given I navigate to page and sign in with invalid credentials             |
| - When I select go to the page form and create a new page             | - When I select go to the page form and create a new page             | - When I select go to the page form and create a new page             | - When I select go to the page form and create a new page             | - When I navigate to page and sign in with valid credentials              |
| - When I confirm the publish page             | - When I confirm the publish page              | - When I confirm the publish page             | - When I confirm the publish page              | - When I navigate to page dashboard page             |
| - When I deleted the page             | - When I edit the page             | - When I select the logout button           | - When I edit  and add a Tag in the page and delete              | - Paso 4: [Acción a Realizar]             |
| - Then I check not exist the page             | - Then I check exist the page edited            | - Then I check not exist the page             | - Then I check not exist the page              | - Then I check navigate to sign in page             |


| Escenario 16: [Crear un nuevo tag publico]  | Escenario 17: [Editar tag publico] | Escenario 18: [Eliminar tag publico] | Escenario 19: [Crear un nuevo tag interno] | Escenario 20: [Editar tag interno] |
|--------------------------------------------|-----------------------------------|-------------------------------------|-------------------------------------------|-----------------------------------|
| Sign in                                    | Sign in                           | Sign in 		               | Sign in             	                   | Sign in         	               |
| Navegar sobre el flujo de tags             | Crear un nuevo tag                | Crear un nuevo tag                  | Navegar sobre el flujo de tags            | Crear un nuevo tag interno        |
| Crear un nuevo tag                         | Guardar cambios                   | Guardar cambios                     | Crear un nuevo tag interno                | Guardar cambios                   |
| Guardar cambios                            | Editar tag                        | Eliminar tag                        | Guardar cambios                           | Editar tag                        |
| Confirmar creación                         | Confirmar cambios                 | Confirmar eliminación               | Confirmar creación                        | Acción a eliminación              |


   
