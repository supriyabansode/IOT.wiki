import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BOARD)
GPIO.setwarnings(False)
GPIO.setup(3,GPIO.OUT)

while True:
    print ("LED ON")
    GPIO.output(3,True)
    time.sleep(1)
    print ("LED OFF")
    GPIO.output(3,False)
    time.sleep(1)

GPIO.cleanup()
