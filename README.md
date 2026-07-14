# QR-code

import qrcode

ssid = 
password = 
security = "WPA"   

wifi_data = f"WIFI:T:{security};S:{ssid};P:{password};;"

img = qrcode.make(wifi_data)

img.save("wifi_qr.png")

print("QR ساخته شد 👍") 
