import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BOARD)
GPIO.setwarnings(False)
GPIO.setup(3,GPIO.IN)
GPIO.setup(11,GPIO.OUT)
GPIO.setup(15,GPIO.OUT)


while True:
    i=GPIO.input(3)

    if i==1:
        GPIO.output(11,GPIO.HIGH)
        GPIO.output(15,GPIO.HIGH)
        print ("Detected")
        time.sleep(1)
        
    if i==0:
        print ("not detected")
        GPIO.output(11,GPIO.LOW)
        GPIO.output(15,GPIO.LOW)

        time.sleep(1)
