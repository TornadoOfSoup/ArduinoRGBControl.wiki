This probably isn't where this should go, but:

    int redPin = 11;
    int greenPin = 10;
    int bluePin = 9;

    void setup() {
      pinMode(redPin, OUTPUT);
      pinMode(greenPin, OUTPUT);
      pinMode(bluePin, OUTPUT);

      Serial.begin(9600);
      Serial.setTimeout(50);
    }

    void loop() {
      digitalWrite(laserPin, HIGH);
      String text = Serial.readString();
      if (text.length() > 0) {
        int red = text.substring(0,3).toInt();
        int green = text.substring(4,7).toInt();
        int blue = text.substring(8,11).toInt();
        setColor(red, green, blue);
      }
    }

    void setColor(int red, int green, int blue)
    {
      #ifdef COMMON_ANODE
        red = 255 - red;
        green = 255 - green;
        blue = 255 - blue;
      #endif
      analogWrite(redPin, red);
      analog`Write(greenPin, green);
      analogWrite(bluePin, blue);  
    }