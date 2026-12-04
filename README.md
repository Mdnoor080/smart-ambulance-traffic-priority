# smart-ambulance-traffic-priority
Smart Ambulance Detection & Traffic Signal Priority System
A low-cost, router-free prototype that gives an ambulance a green signal. The ambulance unit sends an emergency packet over ESP-NOW; the traffic signal unit forces the ambulance lane to GREEN and the cross lane to RED, confirms the ambulance has crossed using an IR sensor, then safely returns to the normal cycle. Live events are streamed to a Raspberry Pi / laptop dashboard.
Final-year ECE project, HKBK College of Engineering, Bengaluru (VTU).
How it works
Ambulance unit (ESP8266) toggles emergency mode with a push button. While active, the buzzer and LED blink and an ESP-NOW packet is re-sent continuously.
Signal unit (ESP32) receives the packet and switches to priority: Lane 1 (ambulance corridor) GREEN, Lane 2 (cross traffic) RED.
An IR obstacle sensor at the roadside confirms the ambulance has passed. A 5 second clearance countdown then restores normal operation.
Fail-safe: if no packet is received for 5 seconds (ambulance out of range or switched off), the signal returns to normal.
Incident lockout: after a run, repeated beacons from the same ambulance are ignored until its button is toggled off, so it cannot re-trigger the junction by accident.