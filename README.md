from turtle import *
import random
 
screen = Screen()
screen.bgcolor("#87CEEB")
screen.title("Мой мир")
 
t = Turtle()
t.speed(0)
t.hideturtle() #скрыть значок черепашки

def paint_house():
    t.penup()
    t.goto(-240, -250)
    t.pendown()
    t.color("#8B4513")
    t.begin_fill()

for _ in range(2):
        t. forward(160)
        t. left (90)
        t. forward(280)
        t. left (90)
        
t.end_fill()

paint_house() 
#перехожу к отрисовке солнца
t.penup()
t.goto(100, 100)
t.pendown()
t.color("orange")
t.color("yellow")
t.begin_fill()
t.circle(60)
t.end_fill()
