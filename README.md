# julietapereyra_tpUNTREF[caso 3.py](https://github.com/user-attachments/files/23070157/caso.3.py)
import requests

# Hacer GET a Pikachu
url = "https://pokeapi.co/api/v2/pokemon/pikachu/"
response = requests.get(url)

# Verificar que lo que se pidio esta bien 
if response.status_code == 200:
    data = response.json()  
    
    #Verificar experiencia base
    base_experience = data.get("base_experience", 0)
    if 10 < base_experience < 1000:
        print(f"La experiencia base de Pikachu ({base_experience}) está dentro del rango correcto.")
    else:
        print(f"La experiencia base de Pikachu ({base_experience}) NO está dentro del rango correcto.")
    
    # Verificar tipo
    tipos = [t['type']['name'] for t in data.get("types", [])]
    if "electric" in tipos:
        print("Pikachu tiene el tipo 'electric'.")
    else:
        print(f" Pikachu no tiene el tipo 'electric'. Tiene: {tipos}")
else:
    print(f"Error al obtener datos de Pikachu. Código HTTP: {response.status_code}")
