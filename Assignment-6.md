import RPi.GPIO as GPIO     #it contains config for all pins 
import time                 #for sleep
import dht11                #dht11 senor so include those package
import datetime

#initialization
GPIO.setwarnings(False)
GPIO.setmode(GPIO.BOARD)
GPIO.setup(37,GPIO.OUT)     #for alarm

#read data using pin 14
instance=dht11.DHT11(pin=5) #for reading

while True:
    result=instance.read()
    if result.is_valid():
       print('last valid input : '+ str(datetime.datetime.now()))
       print('temperature= %d C' % result.temperature)
       print('humidity= %d ' % result.humidity)
    if result.temperature>=25:
       GPIO.output(37,True)
       print('-------------temperature above 25 alert------------')
    else :
       GPIO.output(37,False)
       
    time.sleep(1) 