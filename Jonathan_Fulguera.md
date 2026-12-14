INICIO
DEFINIR
    	DEFINIR pin, pinCorrecto Como Numero
    	DEFINIR saldo, monto Como Numero

    	pinCorrecto = 7777
    	saldo = 100000

    	MOSTRAR "Bienvenido al cajero automatico"
    	MOSTRAR "Ingrese su PIN:"
   	 LEER pin

    	SI pin = pinCorrecto ENTONCES

        		MOSTRAR "PIN correcto"
       		MOSTRAR "Ingrese el monto que desea retirar:"
      		LEER monto

        		SI monto > 0 ENTONCES

            	SI monto <= saldo ENTONCES

                	saldo = saldo - monto

               	MOSTRAR "Retiro realizado correctamente"
                	MOSTRAR "Su saldo restante es: ", saldo

            	SINO

                		MOSTRAR "Saldo insuficiente"

            	FIN SI

        		SINO

            		MOSTRAR "El monto ingresado no es valido"

        		FIN SI

    		SINO

        			MOSTRAR "PIN incorrecto. Operacion cancelada"

    		FIN SI
FIN ALGORITMO
