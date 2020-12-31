# Our Vision #
  To create a Smart Home Automation & Security System (SHASS) from end-to-end that is built from the ground up with two key goals in mind.
  * Easy to set up and use
  * Complete local use with cloud use as an option.

## How do we accomplish this ##
  We can accomplish this by looking at what others have done and make it better. By looking at some of the best [Home Controllers](https://ubidots.com/blog/open-source-home-automation) already out there. We can also look at whats been done in for open source [Sensors & Actuators](https://www.mysensors.org/). Then we decide what our standard communication will be. There is some great work being done here as well, with the [Project Connected Home over IP](https://zigbeealliance.org/news_and_articles/project-development-to-reality/) project.

## Technology Tree ##
  To help get started quickly and to simplify maintenance we will use the following technologies to build the system, sensors, & actuators
  * Sensors & Actuators: Arduino ([ESP32](https://lastminuteengineers.com/esp32-arduino-ide-tutorial/)/[433](https://quartzcomponents.com/blogs/electronics-projects/getting-started-with-rf-modul-interfacing-433mhz-rf-transmitter-receiver-module-with-arduino-uno)) platforms - Arduino code
  * Gateway: Arduino (Arduino Code) and/or Raspberry PI [(dotNet Core)](https://www.tutorialsteacher.com/core/dotnet-core)
  * MQTT: MQTTnet -  [(dotNet Core)](https://www.tutorialsteacher.com/core/dotnet-core)
  * Home Controller/Hub:  [(dotNet Core)](https://www.tutorialsteacher.com/core/dotnet-core)
  * User Interface (UI): MS [Blazor (WASM)](https://blazor-university.com/overview/what-is-blazor/)



## Core Product ##
  Our Core Product will have the following:
  * A base Controller that publishes and subscribes to a MQTT server. It also provices events for the UI and other services.
  * A UI that recieves events from the controller to update users and set configurations for the system
  * A MQTT server that handles communication between the Gateway and the Controller through a Pub/Sub topics process.
  * A Gateway that receives input from and sends output to all of the sensors and actuators. The Gateway will communicate to the controller through the MQTT server.
  * A set of default Sensors (to be discussed) the will communicate to the Gateway either by WiFy or RF signals. These sensors will be DIY based off of the Arduino/ESP32 platform.

  ## What's come after the Core Product ##
  * Security System
  * 3rd party adaptors for sensors & actuators
  * Workflow engine for creating [scenes](https://smarthome.calstate.aaa.com/blog/how-to-use-smart-home-scenes#:~:text=Let%27s%20start%20with%20defining%20a,run%20the%20Sleep%20scene.%22) and automation
  * Data Modeling, Machine Learning and AI.
  * Voice Assistance.
  * Working with houses are ready wired for sensors and actuators
  * More to come with planning.
