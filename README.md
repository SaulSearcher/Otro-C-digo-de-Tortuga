# Otro-C-digo-de-Tortuga
El penúltimo código de tortuga creado para la Actividad de la clase 11 en CreaBots
import turtle
import math

# Configuración de la ventana
pantalla = turtle.Screen()
pantalla.title("Gráfica de la función coseno con Turtle")
pantalla.setworldcoordinates(-360, -1.5, 360, 1.5)  # Ejes: (xmin, ymin, xmax, ymax)

# Crear tortuga para dibujar los ejes
ejes = turtle.Turtle()
ejes.speed(0)

# Eje X
ejes.penup()
ejes.goto(-360, 0)
ejes.pendown()
ejes.goto(360, 0)

# Eje Y
ejes.penup()
ejes.goto(0, -1.5)
ejes.pendown()
ejes.goto(0, 1.5)

# Crear tortuga para graficar coseno
grafica = turtle.Turtle()
grafica.color("blue")   # Color azul para el coseno
grafica.speed(0)
grafica.penup()

# Dibujar la función coseno
for x in range(-360, 361):
    y = math.cos(math.radians(x))  # Convertimos grados a radianes
    if x == -360:
        grafica.goto(x, y)
        grafica.pendown()
    else:
        grafica.goto(x, y)

# Mantener la ventana abierta
pantalla.mainloop()
