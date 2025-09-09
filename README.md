# Home-automation-with-IoT
A  simple home automation project to control home applicanes using ESP8266 wifi module
#include <ESP8266WiFi.h>
#include <ESP8266WebServer.h>

// Replace with your network credentials
const char *ssid = "YOUR_SSID";
const char *password = "YOUR_PASSWORD";

// Create an ESP8266WebServer object
ESP8266WebServer server(80);

// Relay pins connected to the appliances (example: pin 5 for the relay controlling lights)
const int relayPin1 = 5;  // Change as per your wiring
const int relayPin2 = 4;  // Change as per your wiring

void setup() {
  // Start serial communication
  Serial.begin(115200);

  // Connect to Wi-Fi network
  WiFi.begin(ssid, password);
  Serial.print("Connecting to WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }
  Serial.println("Connected to WiFi");

  // Set relay pins as OUTPUT
  pinMode(relayPin1, OUTPUT);
  pinMode(relayPin2, OUTPUT);
  
  // Initialize relays as OFF
  digitalWrite(relayPin1, LOW);
  digitalWrite(relayPin2, LOW);

  // Serve the control web page
  server.on("/", HTTP_GET, [](){
    String html = "<html><body><h1>Home Automation</h1>";
    html += "<p><a href=\"/on1\">Turn On Light 1</a></p>";
    html += "<p><a href=\"/off1\">Turn Off Light 1</a></p>";
    html += "<p><a href=\"/on2\">Turn On Light 2</a></p>";
    html += "<p><a href=\"/off2\">Turn Off Light 2</a></p>";
    html += "</body></html>";
    server.send(200, "text/html", html);
  });

  // Define actions for controlling appliances
  server.on("/on1", HTTP_GET, [](){
    digitalWrite(relayPin1, HIGH); // Turn on relay for Light 1
    server.send(200, "text/html", "<html><body><h1>Light 1 is ON</h1><a href='/'>Go Back</a></body></html>");
  });

  server.on("/off1", HTTP_GET, [](){
    digitalWrite(relayPin1, LOW); // Turn off relay for Light 1
    server.send(200, "text/html", "<html><body><h1>Light 1 is OFF</h1><a href='/'>Go Back</a></body></html>");
  });

  server.on("/on2", HTTP_GET, [](){
    digitalWrite(relayPin2, HIGH); // Turn on relay for Light 2
    server.send(200, "text/html", "<html><body><h1>Light 2 is ON</h1><a href='/'>Go Back</a></body></html>");
  });

  server.on("/off2", HTTP_GET, [](){
    digitalWrite(relayPin2, LOW); // Turn off relay for Light 2
    server.send(200, "text/html", "<html><body><h1>Light 2 is OFF</h1><a href='/'>Go Back</a></body></html>");
  });

  // Start the server
  server.begin();
  Serial.println("HTTP server started");
}

void loop() {
  server.handleClient();
}
