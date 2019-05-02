 ### Subsystem 2: controlling unit
# Fabrication plan

# Things required
1. PVC pipes
2. steel pipes 
3. DC motor
4. pinion
5. rack
6. dammy shaft
7. acrylic sheet
8. plywood

  ## Fabrication plan
When the ball drops from the circular mesh it overcomes the obstacles.The user controls the movement of the rack & pinion with the help of bluetooth & then catches the ball accordingly.

## Interaction aspect
THE whole controlling unit is controlled by the user with the help of bluetooth.

## Program

void setup() 

{
 pinMode(5,INPUT);
 pinMode(9,OUTPUT);
 pinMode(8,OUTPUT);
 Serial.begin(9600);

}
 
void loop() {
  char data=Serial.read();
if(data=='0')
{
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW); 
}
 else if(data=='2')
{
  digitalWrite(8,LOW);
  digitalWrite(9,LOW); 
}


  

else if(data=='1')
  {
   digitalWrite(8,LOW);
   digitalWrite(9,HIGH);
    
  }

  

}
## Functionality test report
When the ball drops from the circular mesh it overcomes the obstacles.The user controls the movement of the rack & pinion with the help of bluetooth & then catches the ball accordingly.
