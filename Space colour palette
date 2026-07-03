import requests

url="https://api.nasa.gov/planetary/apod?api_key=DEMO_KEY"
try:
  data= requests.get(url).json()
  title= data['title']
  space_palette={
     "deep spacd": "#0B0D17",
     "star white":"#F4F4F9",
     "mebula purple":"#4B0082",
     "galaxy gold":"#D4AF37"

      }
  print(f"inspiration : {title}")
  print("pro desiging palatte")

  for name,hex in space_palette.items():
     print(f"🎨 {name.ljust(15)} : {hex}")

except:
  print("error: check ur connection")
