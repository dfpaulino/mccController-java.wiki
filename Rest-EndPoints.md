#EndPoints

[MCU: create|getAll|getDetails](https://github.com/dfpaulino/mccController-java/wiki/Rest-EndPoints#mcu)

[Timer: getDetails|Update](https://github.com/dfpaulino/mccController-java/wiki/Rest-EndPoints#timer)

[Adc: getDetails|Update](https://github.com/dfpaulino/mccController-java/wiki/Rest-EndPoints#adc)

[IOPorts: getDetails|Update](https://github.com/dfpaulino/mccController-java/wiki/Rest-EndPoints#io-port)
## MCC
1. Add MCC

    **METHOD**: POST

    **URI**: /mcu

    **body:** 
    
       http://localhost:8080/mcc
    
         {
             "created": "21-02-2019 09:24:23",
             "updated": "21-02-2019 09:24:23",
             "inUse": true,
             "id": 1,
             "name": "nameX13",
             "address": "F13",
             "model": "ATMEGA18"
         }
    
    
    model is a ENUM with the supported MCU

1. Get Mcu Details

    **METHOD:** GET

    **URI**:/mcu/{id}?inUse=true|false
   
    
      http://localhost:8080/mcc/1?inUse=true
    
    
        {
            "created": "21-02-2019 09:24:23",
            "updated": "21-02-2019 09:24:23",
            "inUse": true,
            "id": 1,
            "name": "nameX13",
            "address": "F13",
            "model": "ATMEGA18",
            "timers": [
                {
                    "created": "21-02-2019 09:24:23",
                    "updated": "21-02-2019 09:24:23",
                    "inUse": true,
                    "id": 1,
                    "name": "timer0",
                    "mode": "FAST_PWM",
                    "outPutCompareRegister": 128,
                    "pwmPc": 50
                },
                {
                    "created": "21-02-2019 09:24:23",
                    "updated": "21-02-2019 09:24:23",
                    "inUse": true,
                    "id": 2,
                    "name": "timer1",
                    "mode": "FAST_PWM",
                    "outPutCompareRegister": 128,
                    "pwmPc": 50
                },
                {
                    "created": "21-02-2019 09:24:23",
                    "updated": "21-02-2019 09:24:23",
                    "inUse": true,
                    "id": 3,
                    "name": "timer3",
                    "mode": "FAST_PWM",
                    "outPutCompareRegister": 128,
                    "pwmPc": 50
                }
            ],
            "ioPort": [
            {
                "inUse": true,
                "id": 1,
                "portName": "PORTA",
                "value": "0x0",
                "ddb": "0x0"
            },
            {
                "inUse": true,
                "id": 2,
                "portName": "PORTB",
                "value": "0x0",
                "ddb": "0x0"
            },
            {
                "inUse": true,
                "id": 3,
                "portName": "PORTC",
                "value": "0x0",
                "ddb": "0x0"
            },
            {
                "inUse": true,
                "id": 4,
                "portName": "PORTD",
                "value": "0x0",
                "ddb": "0x0"
            }
        ],
        "adcs": [
            {
                "inUse": true,
                "id": 1,
                "adcId": 0,
                "value": 0
            },
            {
                "inUse": true,
                "id": 2,
                "adcId": 1,
                "value": 0
            },
            {
                "inUse": true,
                "id": 3,
                "adcId": 2,
                "value": 0
            },
            {
                "inUse": true,
                "id": 4,
                "adcId": 3,
                "value": 0
            },
            {
                "inUse": true,
                "id": 5,
                "adcId": 4,
                "value": 0
            },
            {
                "inUse": true,
                "id": 6,
                "adcId": 5,
                "value": 0
            },
            {
                "inUse": true,
                "id": 7,
                "adcId": 6,
                "value": 0
            },
            {
                "inUse": true,
                "id": 8,
                "adcId": 7,
                "value": 0
            }
        ]
    }
    
1. Get All Mcu


    **METHOD:** GET

    **URI**:/mcu/all
  
   http://localhost:8080/mcc/all
  
   
       [
           {
               "created": "21-02-2019 09:24:23",
               "updated": "21-02-2019 09:24:23",
               "inUse": true,
               "id": 1,
               "name": "nameX13",
               "address": "F13",
               "model": "ATMEGA18"
           },
           {
               "created": "21-02-2019 09:28:31",
               "updated": "21-02-2019 09:28:31",
               "inUse": true,
               "id": 2,
               "name": "nameX13c",
               "address": "F12",
               "model": "ATMEGA18"
           }
       ]
   


## TIMER

1. get Details by Id

      http://localhost:8080/timer/1?inUse=true

        
        {
            "created": "21-02-2019 09:24:23",
            "updated": "21-02-2019 09:24:23",
            "inUse": true,
            "id": 1,
            "name": "timer0",
            "mode": "FAST_PWM",
            "outPutCompareRegister": 128,
            "pwmPc": 50
        }

1. update value

This should update the OCN of the timer on the MCU

        PUT
        http://localhost:8080/timer/
         {
           "id": 1,
           "mode": "FAST_PWM",
           "outPutCompareRegister": 235
         }
         
      respose
      
          {
              "created": "21-02-2019 09:24:23",
              "updated": "21-02-2019 09:36:14",
              "inUse": true,
              "id": 1,
              "name": "timer0",
              "mode": "FAST_PWM",
              "outPutCompareRegister": 235,
              "pwmPc": 92
          }

## ADC


## IO PORT

1. get port info

  **Method:** GET

   **URI:** /port/{id}

   http://localhost:8080/port/1

    {
        "inUse": true,
        "id": 1,
        "portName": "PORTA",
        "value": "0x0",
        "ddb": "0x0"
    }
    
1. update port value

This should update the OutPut pins of the MCU

   **Method:** PUT

   **body:** empty body

      http://localhost:8080/port/1/value?value=ff

response:

       {
           "inUse": true,
           "id": 1,
           "portName": "PORTA",
           "value": "0xff",
           "ddb": "0x0"
       }

1. update port Data Direction Register
This does not change the DDR on the MCU, only updates the database


   **Method:** PUT

   **body:** empty body

   http://localhost:8080/port/1/ddr?value=ff

    {
        "inUse": true,
        "id": 1,
        "portName": "PORTA",
        "value": "0xff",
        "ddb": "0xff"
    }


# ################################
#
#      Supported Versions MCU
# ###############################
1 ATMEGA32

1.ATMEGA16



#################################
#
#  Types
#################################
###MCU
    "{
    	"name":"nameX13",
    	"address":"0xF13",
    	"model":"ATMEGA32"
    }"
    
