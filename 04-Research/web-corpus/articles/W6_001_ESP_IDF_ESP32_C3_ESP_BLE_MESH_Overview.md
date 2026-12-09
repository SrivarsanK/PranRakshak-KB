---
type: web-article
project: "PranRakshak"
track: "W6_Sensors_Safety_TechDocs"
title: "ESP-IDF ESP32-C3 ESP-BLE-MESH Overview"
url: "https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-guides/esp-ble-mesh/ble-mesh-index.html"
domain: "docs.espressif.com"
published: "authoritative-doc"
words: 1568
keywords:
  - "sensor"
  - "ble"
  - "bluetooth"
  - "mesh"
scraped_at: "2026-12-09T15:00:41+05:30"
---

# ESP-IDF ESP32-C3 ESP-BLE-MESH Overview

- **URL:** https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-guides/esp-ble-mesh/ble-mesh-index.html · **Source:** `Espressif Docs` · **Published:** `authoritative-doc` · **Words:** `1,568`

---

BluetoothÂ® mesh networking enables many-to-many (m:m) device communications and is optimized for creating large-scale device networks.

Devices may relay data to other devices not in direct radio range of the originating device. In this way, mesh networks can span very large physical areas and contain large numbers of devices. It is ideally suited for building automation, sensor networks, and other IoT solutions where tens, hundreds, or thousands of devices need to reliably and securely communicate with one another.

Bluetooth mesh is not a wireless communications technology, but a networking technology. This technology is dependent upon Bluetooth Low Energy (BLE) - a wireless communications protocol stack.

Built on top of Zephyr Bluetooth Mesh stack, the ESP-BLE-MESH implementation supports device provisioning and node control. It also supports such node features as Proxy, Relay, Low power and Friend.

Please see the Architecture for information about the implementation of ESP-BLE-MESH architecture and ESP-BLE-MESH API Reference for information about respective API.

ESP-BLE-MESH is implemented and certified based on the latest Mesh Profile v1.0.1, users can refer here for the certification details of ESP-BLE-MESH.

If you are looking for Wi-Fi based implementation of mesh for ESP32-C3, please check another product by Espressif called ESP-WIFI-MESH. For more information and documentation see ESP-WIFI-MESH .

This section is intended to help you get started with ESP-BLE-MESH for the hardware based on the ESP32-C3 chip by Espressif.

We are going to demonstrate process of setting and operation of a small ESP-BLE-MESH network of three nodes. This process will cover device provisioning and node configuration, and then sending on/off commands to Generic OnOff Server Models on specific nodes.

If you are new to ESP-IDF, please first set up development environment, compile , flash and run example application following top level ESP-IDF Get Started documentation.

Three ESP32-C3 boards, see options .

USB cables to connect the boards.

Computer configured with ESP-IDF.

Mobile phone or tablet running Android or iOS.

Example application bluetooth/esp_ble_mesh/onoff_models/onoff_server code to load to the ESP32-C3 boards.

Mobile App: nRF Mesh for Android or iOS. Optionally you can use some other Apps: EspBleMesh Android App Silicon Labs Android or iOS App

Mobile App: nRF Mesh for Android or iOS. Optionally you can use some other Apps:

Silicon Labs Android or iOS App


## Installation Step by Step ï

This is a detailed roadmap to walk you through the installation process.

Both ESP32-DevKitC and ESP-WROVER-KIT development boards are supported for ESP-BLE-MESH implementation. You can choose particular board through menuconfig: idf.py menuconfig > Example Configuration > Board selection for ESP-BLE-MESH

If you plan to use ESP32-DevKitC , connect a RGB LED to GPIO pins 25, 26 and 27.

Enter the bluetooth/esp_ble_mesh/onoff_models/onoff_server example directory, run idf.py menuconfig to select your board and then run idf.py build to compile the example.

After the bluetooth/esp_ble_mesh/onoff_models/onoff_server example is compiled successfully, users can run idf.py flash to upload the same generated binary files into each of the three development boards.

Once boards are powered on, the RGB LED on each board should turn GREEN .

In this section, we will use the nRF Mesh Android App to demonstrate how to provision an unprovisioned device. Users can also get its iOS version from the App Store.

The Scanner is App's functionality to search for unprovisioned devices in range. Open the App, press Scanner at the bottom and the search will start. After a short while we should see three unprovisioned devices displayed.

Users can select any unprovisioned device, then the App will try to set up a connection with the selected device. After the Bluetooth LE connection is established successfully (sometimes users need to try multiple times to get connected), and proper ESP-BLE-MESH GATT Service is discovered, users can see the IDENTIFY interface button on the screen. The IDENTIFY operation can be used to tell users which device is going to be provisioned.

The IDENTIFY operation also needs some cooperation on the device side, then users can see which device is in the provisioning process. Currently when pressing the IDENTIFY interface button, no signs can been seen from the device except from the log on the serial monitor.

After the IDENTIFY interface button is pressed, users can see the PROVISION interface button.

Then, the App will try to provision the unprovisioned device. When the device is provisioned successfully, the RGB LED on the board will turn off, and the App will implement the following procedures:

Try to reconnect with the node

Connect successfully and discover ESP-BLE-MESH GATT Service

Get Composition Data of the node and add AppKey to it

When all the procedures are finished, the node is configured properly. And after pressing OK , users can see that unicast address is assigned, and Composition Data of the node is decoded successfully.

Sometimes in procedure 2, the App may fail to reconnect with the node. In this case, after pressing OK , users can see that only unicast address of the node has been assigned, but no Composition Data has been got. Then users need to press CONNECT on the top right, and the previously provisioned node will be displayed on the screen, and users need to choose it and try to connect with the node.

After connecting successfully, the App will show the interface buttons which can be used to get Composition Data and add AppKey.

If the device is the second or the third one which has been provisioned by the App, and after pressing CONNECT , users can see two or three nodes on the screen. In this situation, users can choose any device to connect with, once succeed then go back to the main screen to choose the node which needs to be configured.

Here an example of three devices listed.

The left picture shows that the third device is provisioned successfully, but the App failed to connect with it. When it tries to reconnect with the third node, three nodes are displayed on the App.

The right picture shows that after connecting with any node successfully, the App displays the information of the three nodes. Users can see that the App has got the Composition Data of the first and the second nodes, but for the third one, only the unicast address has been assigned to it while the Composition Data is unknown.

When provisioning and initial configuration are finished, users can start to configure the node, such as binding AppKey with each model with the elements, setting publication information to it, etc.

Example below shows how to bind AppKey with Generic OnOff Server Model within the Primary Element.

No need to bind AppKey with the Configuration Server Model, since it only uses the DevKey to encrypt messages in the Upper Transport Layer.

After all the Generic OnOff Server Models within the three elements are bound with proper AppKey, users can use the App to turn on/off the RGB LED.

In the bluetooth/esp_ble_mesh/onoff_models/onoff_server example, the first Generic OnOff Server Model is used to control the RED color, the second one is used to control the GREEN color and the third one is used to control the BLUE color.

The following screenshot shows different board with different color on.

For nRF Mesh iOS App [version 1.0.4], when the node contains more than one element, the App is not behaving correctly. If users try to turn on/off the second or the third Generic OnOff Server Model, the message sent by the App is destinated to the first Generic OnOff Server Model within the Primary Element.

bluetooth/esp_ble_mesh/onoff_models/onoff_server demonstrates how to use ESP-BLE-MESH with a Configuration Server model and a Generic OnOff Server model.

bluetooth/esp_ble_mesh/onoff_models/onoff_client demonstrates how a Generic OnOff Client model operates within a node that also includes a Configuration Server model, and a Generic OnOff Client model.

bluetooth/esp_ble_mesh/provisioner demonstrates how a device act as an ESP-BLE-MESH Provisioner to provision other devices. The Provisioner includes a Configuration Client model and a Generic OnOff Client model.

bluetooth/esp_ble_mesh/fast_provisioning/fast_prov_client and bluetooth/esp_ble_mesh/fast_provisioning/fast_prov_server demonstrate how to perform fast provisioning, allowing up to 100 devices to be provisioned in 60 seconds.

bluetooth/esp_ble_mesh/sensor_models/sensor_client and bluetooth/esp_ble_mesh/sensor_models/sensor_server demonstrate how to create a Sensor Client model in a Provisioner and a Sensor Server model and a Sensor Setup Server model in an unprovisioned device.

bluetooth/esp_ble_mesh/vendor_models/vendor_client and bluetooth/esp_ble_mesh/vendor_models/vendor_server demonstrate how to create a Vendor Client model in a Provisioner and a Vendor Server model in an unprovisioned device.

bluetooth/esp_ble_mesh/wifi_coexist demonstrates the coexistence feature between Wi-Fi and ESP-BLE-MESH, enabling simultaneous use of both technologies.

bluetooth/esp_ble_mesh/remote_provisioning/rpr_client , bluetooth/esp_ble_mesh/remote_provisioning/rpr_server and bluetooth/esp_ble_mesh/remote_provisioning/unprov_dev demonstrate the new remote provisioning feature introduced in the Mesh Protocol v1.1.

bluetooth/esp_ble_mesh/remote_provisioning/rpr_client and bluetooth/esp_ble_mesh/remote_provisioning/rpr_server the new directed forwarding feature introduced in Mesh Protocol v1.1, where only nodes along the path forward the directed messages, while other nodes do not actively participate.

Espressif Fast Provisioning using ESP-BLE-MESH App

Espressif ESP-BLE-MESH and Wi-Fi Coexistence

1. Provisioner Development

3. ESP-BLE-MESH and Wi-Fi Coexistence


## Bluetooth SIG Documentation ï

BLE Mesh Core Specification

BLE Mesh Protocol v1.1 Specification

BLE Mesh Model Specification

BLE Mesh Model v1.1 Specification

An Intro to Bluetooth Mesh Part 1 / Part 2

The Fundamental Concepts of Bluetooth Mesh Networking, Part 1 / Part 2

Bluetooth Mesh Networking: Friendship

Management of Devices in a Bluetooth Mesh Network

Bluetooth Mesh Security Overview

Provisioning a Bluetooth Mesh Network Part 1 / Part 2

Thank you! We received your feedback.

If you have any comments, fill in Espressif Documentation Feedback Form .

Let us know how we can improve this page by filling in Espressif Documentation Feedback Form .

---

## Extracted Reference Links

- [ESP-IDF Programming Guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/index.html)
- [Get Started](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/get-started/index.html)
- [API Reference](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-reference/index.html)
- [Hardware Reference](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/hw-reference/index.html)
- [API Guides](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-guides/index.html)
- [Application Startup Flow](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-guides/startup.html)
- [Bluetooth Â® Architecture](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-guides/bt-architecture/index.html)
- [Bluetooth Â® Low Energy](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-guides/ble/index.html)
- [Feature List](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-guides/esp-ble-mesh/ble-mesh-feature-list.html)
- [Architecture](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-guides/esp-ble-mesh/ble-mesh-architecture.html)
- [FAQ](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-guides/esp-ble-mesh/ble-mesh-faq.html)
- [Terminology](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-guides/esp-ble-mesh/ble-mesh-terminology.html)
- [Bootloader](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-guides/bootloader.html)
- [Build System](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-guides/build-system.html)
- [Build System v2](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-guides/build-system-v2.html)
