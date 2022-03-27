TO DO

# Home Assistant Minimal Config
/config/configuration.yaml

	# Minimal config for tekmar-packetserv
	config:
	frontend:
	system_health:
	usb:
	
	group: !include groups.yaml
	automation: !include automations.yaml
	script: !include scripts.yaml
	scene: !include scenes.yaml
