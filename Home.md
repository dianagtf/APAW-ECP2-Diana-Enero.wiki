# Arquitectura de un mini API-Rest simulado  
## Estado del código  
![TravisCI](https://travis-ci.org/dianagtf/APAW-ECP2-Diana-Enero.svg?branch=develop)

## Tecnologías necesarias  
* Java  
* Maven  
* Eclipse  
* GitHub  
* Travis-CI  
* Sonarcloud  

## Análisis  
![](https://github.com/miw-upm/APAW-api-themes/raw/develop/docs/api-architecture-simulation-analysis.png)

## Entities  
![](https://raw.githubusercontent.com/dianagtf/APAW-ECP2-Diana.Armijo/master/entities/ECP-professional-order.png)  

## API REST  

## Issue#01: Crear nuevo "Professional" POST /professionals  
  Se puede poner varias veces el mismo professional.  

Ejemplo: CREATE/professionals  


| Entrada                        | Respuesta       | Respuesta sin fecha                                         |
|--------------------------------|-----------------|-------------------------------------------------------------|
| `phone` `long` teléfono | `CREATED (201)` | `BAD_REQUEST(400)`   `{"error":"ProfessionalIDNotFoundException}` `{"error": "RequestInvalidException"}` | 

## Issue#02: Leer "Professional" GET /professionals/{phone}    

Ejemplo: GET /professionals/11111  


| Entrada                        | Respuesta       | Respuesta sin fecha                                         |
|--------------------------------|-----------------|-------------------------------------------------------------|
|  | `Ok(200)` | `BAD_REQUEST(400)`   `{"error":"ProfessionalNotFoundException}` `{"error": "RequestInvalidException"}` |

## Issue#03: Crear nuevo "Order" POST /orders  
  Se puede poner varias veces el mismo order.  

Ejemplo: CREATE/orders  


| Entrada                        | Respuesta       | Respuesta sin fecha                                         |
|--------------------------------|-----------------|-------------------------------------------------------------|
| `id` `String` de la order  | `CREATED (201)` | `BAD_REQUEST(400)`   `{"error":"ProfessionalPhoneNotFoundException}` `{"error": "RequestInvalidException"}` | 

## Issue#04: Leer "Order" GET /orders/{id}    

Ejemplo: GET /orders/1  


| Entrada                        | Respuesta       | Respuesta sin fecha                                         |
|--------------------------------|-----------------|-------------------------------------------------------------|
|  | `Ok(200)` | `BAD_REQUEST(400)`   `{"error":"OrderIdNotFoundException}` `{"error": "RequestInvalidException"}` |


 