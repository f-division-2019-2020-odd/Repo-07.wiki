# DISPENCING UNIT

# Subsystem
****
# Dispensing UNIT
****
# Fabrication plan
****
### Dispensing unit made from FOAM SHEET LIKE BOX.
### Foam sheets cutting and sanSubsystem
****
# Dispensing & collecting & unit
****
# Fabrication plan
****
### Dispensing unit made from plastic box.
### Foam sheets cutting and sanding.
### a aluminium rod is passed through the foam sheet box.and a 60rpm dc motor is attached into it.
### A DC motor runs by the program and the whole plastic box is tilted.
****

****
# Interaction ascpects details   
### Data interaction-data is send and recieved between computer and arduino.
### Energy interaction-Power is supplied to DC motor by 12v adapter.
****
# Program

void setup() 
{
  Serial.begin(9600);
 pinMode(8,OUTPUT);
  pinMode(9,OUTPUT); // put your setup code here, to run once:
pinMode(7,INPUT);// IR_sensor
}

void loop() 
{
  int IR_state=digitalRead(7);
  Serial.println(IR_state);
  
  if(IR_state==1)
  {
    digitalWrite(8,LOW);
    digitalWrite(9,LOW);
  }
    else if(IR_state==0)
  {
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  delay(3000);
digitalWrite(8,LOW);
digitalWrite(9,HIGH);
delay(3000);
digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  delay(3000);
digitalWrite(8,HIGH);
digitalWrite(9,HIGH);
delay(6000);
}

# IMAGE

![](https://github.com/f-division-2019-2020-odd/Repo-07/blob/master/Screenshot%20(41).png)

# INGERATED SYSTEM


![](https://github.com/f-division-2019-2020-odd/Repo-07/blob/master/final.jpeg)