# BAE 305 Final Project

Project: Arduino Claw Machine

Group Members:
- Anastasia Myers
- Lauren Shackleford
- Rebecca Stacy

## Summary

## Code
Skeleton for claw machine functions:
``` c++
#include <Servo.h>

Servo clawServoX; // Servo motor for horizontal movement
Servo clawServoY; // Servo motor for vertical movement

int clawXPos = 90; // Initial horizontal position
int clawYPos = 90; // Initial vertical position

int buttonPinXPlus = 2; // Button pin for moving claw right
int buttonPinXMinus = 3; // Button pin for moving claw left
int buttonPinYPlus = 4; // Button pin for moving claw down
int buttonPinYMinus = 5; // Button pin for moving claw up
int clawGrabPin = 6; // Pin for controlling claw grab action

void setup() {
  clawServoX.attach(9); // Attach servo for horizontal movement to pin 9
  clawServoY.attach(10); // Attach servo for vertical movement to pin 10
  
  pinMode(buttonPinXPlus, INPUT_PULLUP);
  pinMode(buttonPinXMinus, INPUT_PULLUP);
  pinMode(buttonPinYPlus, INPUT_PULLUP);
  pinMode(buttonPinYMinus, INPUT_PULLUP);
  pinMode(clawGrabPin, OUTPUT);
}

void loop() {
  // Read buttons to control claw movement
  if (digitalRead(buttonPinXPlus) == LOW && clawXPos < 180) {
    clawXPos += 5;
  }
  if (digitalRead(buttonPinXMinus) == LOW && clawXPos > 0) {
    clawXPos -= 5;
  }
  if (digitalRead(buttonPinYPlus) == LOW && clawYPos < 180) {
    clawYPos += 5;
  }
  if (digitalRead(buttonPinYMinus) == LOW && clawYPos > 0) {
    clawYPos -= 5;
  }

  // Move servos to desired positions
  clawServoX.write(clawXPos);
  clawServoY.write(clawYPos);

  // Implement logic for claw grab action
  if (/* condition for grabbing */) {
    digitalWrite(clawGrabPin, HIGH);
  } else {
    digitalWrite(clawGrabPin, LOW);
  }

  // Add delay to avoid rapid button press
  delay(100);
}
```

Code from app lab to implement claw functions into app with simple user-interface
``` c++
 #include <SoftwareSerial.h>

//Create software serial object to communicate with HC-08
SoftwareSerial mySerial(3, 2); //HC-05 Tx & Rx is connected to Arduino #3 & #2

const byte numChars = 6;
char receivedChars[numChars];   // an array to store the received data
char tempChars[numChars];

char botDirection[1] = {0};
int botSpeed = 0;
int motorSpeed = 0;

boolean newData = false;

/********************************************************************************/
const int AIN1 =13;           
const int AIN2 = 12;           
const int PWMA = 11;           

const int PWMB = 10;           
const int BIN2 = 9;           
const int BIN1 = 8;         

const int driveTime = 20;                              
const int turnTime = 8;                                  

float duration, distance; 

String botDirection;         
String speed;                  



void setup()
{
   mySerial.begin(9600);         //Default Baud Rate for software serial communications
   /********************************************************************************/

  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);        

  Serial.println("Enter a direction followed by a distance and a speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("1 = low, 2 = medium, 3 = high");
  Serial.println("Example command: f 1");


}

/********************************************************************************/

void loop()
{
  if (true)
  {                                                     
    if (Serial.available() > 0)                         
    {
      botDirection = Serial.readStringUntil(' ');       
      speed = Serial.readStringUntil(' ');             
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(speed);


      int mSpeed = 0;
      if (speed == "1") {
        mSpeed = 100; 
      } else if (speed == "2") {
        mSpeed = 150; 
      } else if (speed == "3") {
        mSpeed = 200; 
      }

      
      if (botDirection == "f")                         
      {
        rightMotor(mSpeed);                                
        leftMotor(mSpeed);                                 
        
      }
      else if (botDirection == "b")                   
      {
        rightMotor(-mSpeed);                               
        leftMotor(-mSpeed);                                
        
      }
      else if (botDirection == "r")                     
      {
        rightMotor(mSpeed);                               
        leftMotor(-mSpeed);                                 
        
      }
      else if (botDirection == "l")                 
      {
        rightMotor(-mSpeed);                               
        leftMotor(mSpeed);                               
        
      }
    }
  }
  else
  {
    rightMotor(0);                                  
    leftMotor(0);                                  
  }

  recvWithEndMarker();
//  showNewData();
  if (newData == true)
  {
    strcpy(tempChars, receivedChars);
    parseData();
    showParsedData();
    motorSpeed = botSpeed;
    newData = false;
  }
/********************************************************************************/
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    
    while (mySerial.available() > 0 && newData == false) {
        rc = mySerial.read();

        if (rc != endMarker) {
            receivedChars[ndx] = rc;
            ndx++;
            if (ndx >= numChars) {
                ndx = numChars - 1;
            }
        }
        else {
            receivedChars[ndx] = '\0'; // terminate the string
            ndx = 0;
            newData = true;
        }
    }
}

void parseData() {      // split the data into its parts

    char * strtokIndx; // this is used by strtok() as an index

    strtokIndx = strtok(tempChars," ");      // get the first part - the string
    strcpy(botDirection, strtokIndx); // copy it to messageFromPC
 
    strtokIndx = strtok(NULL, " "); // this continues where the previous call left off
    botSpeed = atoi(strtokIndx);     // convert this part to an integer


/********************************************************************************/

void rightMotor(int motorSpeed)                       
{
  if (motorSpeed > 0)                                 
  {
    digitalWrite(AIN1, HIGH);                         
    digitalWrite(AIN2, LOW);                          
  }
  else if (motorSpeed < 0)                            
  {
    digitalWrite(AIN1, LOW);                          
    digitalWrite(AIN2, HIGH);                         
  }
  else                                                
  {
    digitalWrite(AIN1, LOW);                          
    digitalWrite(AIN2, LOW);                          
  }
  analogWrite(PWMA, abs(motorSpeed));                 
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        
{
  if (motorSpeed > 0)                                 
  {
    digitalWrite(BIN1, HIGH);                         
    digitalWrite(BIN2, LOW);                         
  }
  else if (motorSpeed < 0)                            
  {
    digitalWrite(BIN1, LOW);                          
    digitalWrite(BIN2, HIGH);                         
  }
  else                                                
  {
    digitalWrite(BIN1, LOW);                         
    digitalWrite(BIN2, LOW);                          
  }
  analogWrite(PWMB, abs(motorSpeed));                 

                          
  }
}
```

Combine and add to above codes for final working code