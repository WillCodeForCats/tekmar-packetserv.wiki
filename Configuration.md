The `tekmar-packetserv` Add-On is tested on a Raspberry Pi 3A+ with 512MB RAM running the Home Assistant OS. In order to use Home Assistant on small platform like the Pi 3A+, a minimum `configuration.yaml` file is recommended to disable unnecessary things and save resources.

You can run the `tekmar-packetserv` outside of Home Assistant if you want, but the Add-On method is used to keep everything in the same ecosystem so that anyone who wants to use it doesn't need to work outside of Home Assistant. Documentation will only refer to the add-on.

## Tekmar Packet Server Configuration

To configure the add-on select your serial port or USB serial adapter.

Optionally configure the IP access list to limit connections to a specific host or network.

Enable external network access for the integration by exposing port 3000 in network settings.

<img width="656" alt="Screenshot 2023-03-24 at 10 38 33 AM" src="https://user-images.githubusercontent.com/48533968/227600229-8298a37c-6465-4f88-9392-f71cb27afa6e.png">

## Home Assistant Minimum Configuration
If you run the add-on on a separate, dedicated HA instance the following minimum configuration is recommended

Install the Home Assistant Add-on: File editor

File: `/config/configuration.yaml`

    # Disable the default setup of Home Assistant
    #default_config:
    
    # Minimal config for tekmar-packetserv
    config:
    frontend:
    hardware:
    system_health:
    usb:
    
    #group: !include groups.yaml
    #automation: !include automations.yaml
    #script: !include scripts.yaml
    #scene: !include scenes.yaml

For more information on `default_config:` see: https://www.home-assistant.io/integrations/default_config/