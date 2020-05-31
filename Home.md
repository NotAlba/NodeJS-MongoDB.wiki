Bienvenido a la Wiki del proyecto.

**COLECCIONES:**
### Restaurant: Coleccion que almacena la información básica del Restaurante
### counter: Coleccion que hace intermediario para obtener un id secuencial para sustituir el _id base de Mongo


Modelo de los documentos de Mongo:


Restaurant{
"_id":"0",
"name":"Wonderland",
"location":"Calle de las Maravillas",
"poblation":"Barcelona",
"pnumber":"777777777",
"cp":"07878",
"categories":["Milkshakes","Hamburgueseria"],
"coordenades":{"lat":"41.697177385938105","lon":"1.999999999999993"},
"horari":[
    {"diaSetmana":{"$numberInt":"1"},"horaIni":"closed","horaFi":"closed"},
    {"diaSetmana":{"$numberInt":"2"},"horaIni":"12:00","horaFi":"00:00"},
    {"diaSetmana": {"$numberInt":"3"},"horaIni":"closed","horaFi":"closed"},
    {"diaSetmana": {"$numberInt":"4"},"horaIni":"12:00","horaFi":"00:00"},
    {"diaSetmana": {"$numberInt":"5"},"horaIni":"12:00","horaFi":"00:00"},
    {"diaSetmana": {"$numberInt":"6"},"horaIni":"12:00","horaFi":"00:00"},
    {"diaSetmana":{"$numberInt":"7"},"horaIni":"12:00","horaFi":"00:00"}]
}

counters{
"_id":"productid",
"sequence_value":{"$numberDouble":"7"}
}