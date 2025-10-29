from flask import Flask, jsonify, request, render_template_string

app = Flask(__name__)

# Diccionario inicial de dispositivos
dispositivos = {
    "router01": {
        "id": "router01",
        "nombre": "Router Principal",
        "descripcion": "Router de borde para salida a Internet",
        "ip": "192.168.1.1",
        "mac": "00:1A:2B:3C:4D:5E",
        "ubicacion": "Sala de servidores",
        "tipo": "Router",
        "otros": ""
    }
}


