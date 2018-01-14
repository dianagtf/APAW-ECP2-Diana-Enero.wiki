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


| Entrada                        | Respuesta       | Respuesta sin profesional                                         |
|--------------------------------|-----------------|-------------------------------------------------------------|
| `phone` `long` teléfono | `CREATED (201)` | `BAD_REQUEST(400)`   `{"error":"ProfessionalIDNotFoundException}` `{"error": "RequestInvalidException"}` | 

## Issue#02: Leer "Professional" GET /professionals/{phone}    

Ejemplo: GET /professionals/11111  


| Entrada                        | Respuesta       | Respuesta si teléfono no existe o no es entero              |
|--------------------------------|-----------------|-------------------------------------------------------------|
|  | `Ok(200)` | `BAD_REQUEST(400)`   `{"error":"ProfessionalNotFoundException}` `{"error": "RequestInvalidException"}` |

## Issue#03: Crear nuevo "Order" POST /orders  
  Se puede poner varias veces el mismo order.  

Ejemplo: CREATE/orders  


| Entrada                        | Respuesta       | Respuesta sin order                                         |
|--------------------------------|-----------------|-------------------------------------------------------------|
| `amount` `String` de la order  | `CREATED (201)` | `BAD_REQUEST(400)`   `{"error":"ProfessionalPhoneNotFoundException}` `{"error": "RequestInvalidException"}` | 

## Issue#04: Leer "Order" GET /orders/{id}    

Ejemplo: GET /orders/1  


| Entrada                        | Respuesta       | Respuesta si id no existe o no es entero                    |
|--------------------------------|-----------------|-------------------------------------------------------------|
|  | `Ok(200)` | `BAD_REQUEST(400)`   `{"error":"OrderIdNotFoundException}` `{"error": "RequestInvalidException"}` |

## Issue#05: Crear nuevo "Level" POST /levels  
  Se puede poner varias veces el mismo order.  

Ejemplo: CREATE/levels  


| Entrada                        | Respuesta       | Respuesta sin order                                         |
|--------------------------------|-----------------|-------------------------------------------------------------|
| `id` `String` de nivel  | `CREATED (201)` | `BAD_REQUEST(400)`   `{"error":"LevelIdNotFoundException}` `{"error": "RequestInvalidException"}` | 

## Issue#06: Leer "Order" GET /levels/{id}    

Ejemplo: GET /levels/1  


| Entrada                        | Respuesta       | Respuesta si id no existe o no es entero                    |
|--------------------------------|-----------------|-------------------------------------------------------------|
|  | `Ok(200)` | `BAD_REQUEST(400)`   `{"error":"LevelIdNotFoundException}` `{"error": "RequestInvalidException"}` |

 