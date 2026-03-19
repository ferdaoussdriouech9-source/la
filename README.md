# la
from turtle import *
speed(10)
pensize(2)
def white_square():
    color('black', 'white')
    begin_fill()
    for i in range(4):
        forward(50)
        right(90)
    end_fill()
def black_square():
    color('black')
    begin_fill()
    for i in range(4):
        forward(50)
        right(90)
    end_fill()
penup()
goto(-200, 50)
pendown()
for i in range(4):
    black_square()
    forward(50)
    white_square()
    forward(50)
penup()
goto(-200, 0)
pendown()
for i in range(4):
    white_square()
    forward(50)
    black_square()
    forward(50)
penup()
goto(-200, -50)
pendown()
for i in range(4):
    black_square()
    forward(50)
    white_square()
    forward(50)
hideturtle()
exitonclick()
