INICIO 

    DEFINIR servicioSeleccionado, productos, diaTurno, horaTurno Como Texto
    DEFINIR datosPersonales Como Texto
    DEFINIR stockDisponible, turnoDisponible Como Booleano
    DEFINIR numeroTurno Como Numero

    stockDisponible <- Falso
    turnoDisponible <- Falso
    numeroTurno <- 0


    MOSTRAR  "       BIENVENIDO A AUTOSERVICIOJUAN"

    MOSTRAR  "Seleccione el servicio que desea:"
    MOSTRAR  "1. Compra online"
    MOSTRAR  "2. Ofertas mensuales"
    MOSTRAR  "3. Otros servicios"

    LEER  servicioSeleccionado



    Si (servicioSeleccionado = "1") O (servicioSeleccionado = "2") O (servicioSeleccionado = "3") Entonces


        MOSTRAR  "Seleccione los productos que desea comprar:"
        LEER productos

        MOSTRAR  "Consultando stock y precios..."

        Leer stockDisponible

        Mientras stockDisponible = Falso Hacer

            MOSTRAR  "No hay disponibilidad de los productos."
            MOSTRAR  "Puede existir falta de stock o cambio de precio."
            MOSTRAR  "Por favor, vuelva a seleccionar los productos."

            LEER productos

            MOSTRAR  "Consultando nuevamente stock y precios..."
            LEER stockDisponible

        FIN MIENTRAS

        MOSTRAR  "¡Los productos se encuentran disponibles!"


        MOSTRAR  "Seleccione el día para retirar o recibir su pedido:"
        LEER diaTurno

        MOSTRAR  "Seleccione el horario deseado:"
        LEER horaTurno

        MOSTRAR  "Consultando disponibilidad del turno..."
        LEER turnoDisponible

        MIENTRAS turnoDisponible = Falso Hacer

            MOSTRAR  "No hay disponibilidad para ese horario."
            MOSTRAR  "Por favor, seleccione otro día y horario."

            MOSTRAR  "Ingrese un nuevo día:"
            LEER diaTurno

            MOSTRAR  "Ingrese un nuevo horario:"
            LEER horaTurno

            MOSTRAR  "Consultando disponibilidad del turno..."
            LEER turnoDisponible

        FIN MIENTRAS

        MOSTRAR  "¡Turno disponible!"
        MOSTRAR  "Complete sus datos personales:"
        LEER datosPersonales


        MOSTRAR  "Confirme su reserva."
        MOSTRAR  "Cliente: ", datosPersonales
        MOSTRAR  "Servicio seleccionado: ", servicioSeleccionado
        MOSTRAR  "Productos: ", productos
        MOSTRAR  "Día del turno: ", diaTurno
        MOSTRAR  "Horario: ", horaTurno

        numeroTurno <- numeroTurno + 1

        MOSTRAR  "¡Reserva confirmada con éxito!"
        MOSTRAR  "Número de turno: ", numeroTurno

        MOSTRAR  "Enviando confirmación al cliente..."
        MOSTRAR  "El almacén recibe el pedido."
        MOSTRAR  "Preparando la compra..."

        MOSTRAR  "El cliente puede retirar o recibir su pedido."
        MOSTRAR  "¡Gracias por elegir AutoServicioJuan!"

    SINO

        MOSTRAR  "El servicio seleccionado no es válido."

    FIN SI

    	MOSTRAR  "FIN DEL ALGORITMO"

FIN
