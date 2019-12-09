## subsystem
mixing unit
# fabrication plan

mixing unit made from plastic box 

Acrylic linkage made from laser cutting

Aluminium rods drilled and grindened

turbine are attached to aluminum rod

# intraction ascepts details

Data Interaction - data is sent and recieved between computer and arduino

Energy Interaction - Power is supplied to dcmotor by 5V adapter.

Spatial Interaction - The linkages of dcmotor1 and dcmotor2 are connected to board by,nuts and bolts

# program
void setup() {
 pinMode(11,OUTPUT);//for mixing
  pinMode(12,OUTPUT); 
  pinMode(7,INPUT);// IR_sensor
  Serial.begin(9600);// put your setup code here, to run once:
}

void loop()
 {
int IR_state=digitalRead(7);
  Serial.println(IR_state);
  
  if(IR_state==1)
  {    
    digitalWrite(11,LOW);
    digitalWrite(12,LOW);
  }
  else if(IR_state==0)
  {
  digitalWrite(11,LOW);
  digitalWrite(12,HIGH); 
  delay(10000);
  
  digitalWrite(11,HIGH);
  digitalWrite(12,LOW);
  delay(10000);
  
  digitalWrite(11,LOW);
  digitalWrite(12,LOW); 
  delay(1000); 
}

# photo
![](https://github.com/f-division-2019-2020-odd/Repo-07/blob/master/WhatsApp%20Image%202019-12-09%20at%2013.38.01.jpeg?raw=true)