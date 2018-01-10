# Arquitectura de un mini API-Rest simulado  
## Estado del código  
![TravisCI](https://travis-ci.org/dianagtf/APAW-ECP2-Diana.Armijo.svg?branch=develop)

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

## Crear nuevo "Professional" POST /professionals  
  Se puede poner varias veces la misma ciudad, pero no dejar vacío el teléfono, ni repetirlo.  

Ejemplo: CREATE/professionals  


| Entrada                        | Respuesta       | Respuesta sin fecha                                         |
|--------------------------------|-----------------|-------------------------------------------------------------|
| `phone` `long` teléfono | `CREATED (201)` | `BAD_REQUEST(400)`   `{"error":"ProfessionalIDNotFoundException}` `{"error": "RequestInvalidException"}` | 

