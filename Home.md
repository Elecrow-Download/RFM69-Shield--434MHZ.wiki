The RFM69 Shield- 434MHZ is an inexpensive and versatile radio module. You can use it to send text or binary data between two or hundreds of modules, It's perfect for building inexpensive short-range wireless networks for home automation, citizen science, and more.

![](https://www.elecrow.com/wiki/images/thumb/e/ee/RFM69_Shield1.jpg/400px-RFM69_Shield1.jpg)

Features

Frequency Range = Software configurable from ~240MHz to 980MHz

Sensitivity = -118 dBm

+17 dBm Max Output Power (Configurable)

Data Rate = 1 to 128 kbps

Digital RSSI

Wake-on-radio

Configurable packet structure

Preamble detector

TX and RX 64 byte FIFOs

Low battery detector

Temperature sensor and 8-bit ADC

-40 to +85 °C temperature range

Usage

The RFM69 Sheild is very easy to use.You need at least two of the shield and two Crowduino board. This program is used two this shield.
1.Plug the RFM69 shield into the Crowduino and connect the shield to computer by usb cable.

![](https://www.elecrow.com/wiki/images/thumb/9/90/RFM69002.jpg/500px-RFM69002.jpg)

2.Download the [http://www.elecrow.com/wiki/index.php?title=File:RFM69.zip](1) Library, unzip and put it in the libraries file of Arduino IDE by the path: ..\arduino-1.0.x\libraries;

3.Before you upload the code to your Arduino, you will need to customize it for each node. Use the code below, and make the following changes for each seperate node.

Node 1

Let’s set it up for your FIRST node:

1.Near the top of the code, look for #define NETWORKID, and change the value to 0. This will be the network all your nodes are part of, so it should be the same for all your nodes. (You can of course make this any number from 0 to 255, as long as it’s the same for all your nodes.)

2.Now look for the #define MYNODEID line, and change the value to 1. That will be this node’s address.

3.Look for the #define TONODEID line, and change the value to 2. That will be the other node’s address; the one you’ll be talking to.

4.Below these lines will be a section for defining the radio frequency of your RFM69HCW board. Uncomment the line corresponding to your board’s frequency, and make sure the others are commented (have // in front of them. If you forget it, the frequency is marked on the bottom of your RFM69HCW board).

5.If you want to use encryption, change the #define ENCRYPT value to true, and put a 16-character string of your choice into the ENCRYPTKEY value. This key must be the same for all <>nodes on your network. Keep it a secret!

6.Finally, if you wish to use acknowledgements, set USEACK to true. If not, set it to false. Use the same setting for all your nodes.

7.Now upload the sketch to your FIRST node. Remember that you should set the “Tools/Port” menu to the COM port you wrote down earlier for the FIRST node, and if you’re using a 3.3V Arduino Pro as we recommend, you should set the “Tools/Board” menu to “Arduino Pro or Pro Mini” and “Tools/Processor” to “ATmega328 (3.3V, 8MHz)”

Node 2

Time to modify the sketch for the SECOND node.

Go back up to the #define MYNODEID line, and change the number to 2. That will be this node’s address.

Now look for the #define TONODEID line, and change the number to 1. That will be the other node’s address; the one you’ll be talking to.

See how we swapped the MYNODEID and TONODEID numbers? This way each node will send messages to the other one.

Upload the sketch to your SECOND node. Change the “Tools/Port” menu to the second COM Port you wrote down from above, and upload. That’s it, we’re done!

Load and Modify the Code

Copy the code from the below window into the Arduino IDE (be sure the editing window is completely blank first). After you’ve installed the RFM69 library, you can also find this code in the Arduino IDE under “File / Examples / RFM69 / SFE_RFM69HCW_example.ino”. Don’t forget to make the changes mentioned above.

#include <RFM69.h>
#include <SPI.h>

// Addresses for this node. CHANGE THESE FOR EACH NODE!

#define NETWORKID     0   // Must be the same for all nodes
#define MYNODEID      1   // My node ID
#define TONODEID      2   // Destination node ID

// RFM69 frequency, uncomment the frequency of your module:

#define FREQUENCY   RF69_433MHZ
//define FREQUENCY     RF69_915MHZ

// AES encryption (or not):

#define ENCRYPT       true // Set to "true" to use encryption
#define ENCRYPTKEY    "TOPSECRETPASSWRD" // Use the same 16-byte key on all nodes

// Use ACKnowledge when sending messages (or not):

#define USEACK        true // Request ACKs or not

// Packet sent/received indicator LED (optional):

#define LED           9 // LED positive pin
#define GND           8 // LED ground pin

// Create a library object for our RFM69HCW module:

RFM69 radio;

void setup()
{
  // Open a serial port so we can send keystrokes to the module:

  Serial.begin(9600);
  Serial.print("Node ");
  Serial.print(MYNODEID,DEC);
  Serial.println(" ready");  

  // Set up the indicator LED (optional):

  pinMode(LED,OUTPUT);
  digitalWrite(LED,LOW);
  pinMode(GND,OUTPUT);
  digitalWrite(GND,LOW);

  // Initialize the RFM69HCW:

  radio.initialize(FREQUENCY, MYNODEID, NETWORKID);
  radio.setHighPower(); // Always use this for RFM69HCW

  // Turn on encryption if desired:

  if (ENCRYPT)
    radio.encrypt(ENCRYPTKEY);
}

void loop()
{
  // Set up a "buffer" for characters that we'll send:

  static char sendbuffer[62];
  static int sendlength = 0;

  // SENDING

  // In this section, we'll gather serial characters and
  // send them to the other node if we (1) get a carriage return,
  // or (2) the buffer is full (61 characters).

  // If there is any serial input, add it to the buffer:

  if (Serial.available() > 0)
  {
    char input = Serial.read();

    if (input != '\r') // not a carriage return
    {
      sendbuffer[sendlength] = input;
      sendlength++;
    }

    // If the input is a carriage return, or the buffer is full:

    if ((input == '\r') || (sendlength == 61)) // CR or buffer full
    {
      // Send the packet!


      Serial.print("sending to node ");
      Serial.print(TONODEID, DEC);
      Serial.print(", message [");
      for (byte i = 0; i < sendlength; i++)
        Serial.print(sendbuffer[i]);
      Serial.println("]");

      // There are two ways to send packets. If you want
      // acknowledgements, use sendWithRetry():

      if (USEACK)
      {
        if (radio.sendWithRetry(TONODEID, sendbuffer, sendlength))
          Serial.println("ACK received!");
        else
          Serial.println("no ACK received");
      }

      // If you don't need acknowledgements, just use send():

      else // don't use ACK
      {
        radio.send(TONODEID, sendbuffer, sendlength);
      }

      sendlength = 0; // reset the packet
      Blink(LED,10);
    }
  }

  // RECEIVING

  // In this section, we'll check with the RFM69HCW to see
  // if it has received any packets:

  if (radio.receiveDone()) // Got one!
  {
    // Print out the information:

    Serial.print("received from node ");
    Serial.print(radio.SENDERID, DEC);
    Serial.print(", message [");

    // The actual message is contained in the DATA array,
    // and is DATALEN bytes in size:

    for (byte i = 0; i < radio.DATALEN; i++)
      Serial.print((char)radio.DATA[i]);

    // RSSI is the "Receive Signal Strength Indicator",
    // smaller numbers mean higher power.

    Serial.print("], RSSI ");
    Serial.println(radio.RSSI);

    // Send an ACK if requested.
    // (You don't need this code if you're not using ACKs.)

    if (radio.ACKRequested())
    {
      radio.sendACK();
      Serial.println("ACK sent");
    }
    Blink(LED,10);
  }
}

void Blink(byte PIN, int DELAY_MS)
// Blink an LED for a given number of ms
{
  digitalWrite(PIN,HIGH);
  delay(DELAY_MS);
  digitalWrite(PIN,LOW);
}

Running the Sketches

You now have two nodes that will send messages to each other, but, to use them, we’ll need to open two serial terminals.

One way to do this is to run two separate Arduino IDEs. You’ll have to actually start Arduino twice - you can’t just open a “new” code window from the first IDE.

Set one IDE to the COM port of the first node and the other to the COM port of the second. Then, open serial monitor windows from both IDEs.

In each serial monitor window, you’ll need to set the baud rate to 9600 and make sure the “line ending” dropdown is set to “carriage return.” (The example code uses carriage returns as a signal to send a packet.)

Once both windows are up, you should be able to type messages in the text entry box at the top of one window and press return to send the message to the other window. Try it!

![](https://www.elecrow.com/wiki/images/thumb/4/47/RFM69003.jpg/800px-RFM69003.jpg)


