Bienvenido a la Wiki del proyecto.

Modelo de los documentos de Mongo:

Business{
   "_id":"001",
   "nom":"Wonderland",
   "pobl":"Barcelona",
   "cp":"08493",
   "direccio":"Calle de las maravillas 77",
   "coordenades":{
      "latitud":"41.3851",
      "longitud":"2.1734"
   },
   "horaris":[
      {
         "diaSetmana":1,
         "horaIni":"12:30",
         "horaFi":"17:00"
      },
      {
         "diaSetmana":2,
         "horaIni":"12:30",
         "horaFi":"17:00"
      },
      {
         "diaSetmana":4,
         "horaIni":"12:30",
         "horaFi":"17:00"
      },
      {
         "diaSetmana":5,
         "horaIni":"12:30",
         "horaFi":"17:00"
      },
      {
         "diaSetmana":5,
         "horaIni":"20:00",
         "horaFi":"00:30"
      },
      {
         "diaSetmana":6,
         "horaIni":"12:30",
         "horaFi":"17:00"
      },
      {
         "diaSetmana":6,
         "horaIni":"20:00",
         "horaFi":"01:00"
      },
      {
         "diaSetmana":7,
         "horaIni":"12:30",
         "horaFi":"17:00"
      },
      {
         "diaSetmana":7,
         "horaIni":"20:00",
         "horaFi":"23:00"
      }
   ],
   "categories":[
      "americano",
      "hamburgueseria"
   ],
   "productes":[
      {
         "nom":{
            "ES":"Costillas de la tia Alice",
            "EN":"Auntie Alice's ribs"
         },
         "descripcio":{
            "ES":"Jugosas costillas al estilo de la tia Alice, con su famosa salsa barbacoa",
            "EN":"Auntie Alice's juicy ribs with her famous BBQ sauce"
         },
         "categories":[
            "carne",
            "segundo plato"
         ],
         "preu":"16.00",
         "extres":[
            {
               "ES":"Patatas",
               "EN":"Fries",
               "Preu":"1.5"
            },
            {
               "ES":"Salsa Barbacoa Exxxtra Picante",
               "EN":"BBQ Sauce Exxxtra Spicy"
            }
         ],
         "alergens":[
            {
               "ES":"Presencia Apio y productos derivados",
               "EN":"Presence of celery and derivated products"
            },
            {
               "ES":"Presencia Mostaza y productos derivados",
               "EN":"Presence of Mustard and derivated products"
            }
         ],
         "foto":"img/001_Wonderland_AARibs.png",
         "stock":18
      },
      {
         "nom":{
            "ES":"Batido White Rabbit",
            "EN":"White Rabbit Milkshake"
         },
         "descripcio":{
            "ES":"Dulce batido de vainilla",
            "EN":"Sweet vanilla milkshake"
         },
         "categories":[
            "postre",
            "batido"
         ],
         "preu":"5.00",
         "extres":[
            {
               "ES":"Nata",
               "EN":"Cream",
               "Preu":"2.00"
            },
            {
               "ES":"Chispas de Chocolate",
               "EN":"Chocolate Chips"
            }
         ],
         "alergens":[
            {
               "ES":"Presencia de leche y productos derivados",
               "EN":"Presence of milk and derivated products"
            }
         ],
         "foto":"img/001_Wonderland_WRMilkshake.png",
         "stock":34
      }
   ]
}