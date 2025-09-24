# Workshop_Python_Uppgift1-14
Uggifter 1-14 i Workshop hb


import os

def Uppgift_1():
    
    print("Hej, jag lär mig Python!")


def Uppgift_2():
    
    user_name = input("Hej, vad heter du?\n")
    print(f"Hej {user_name}!")

def Uppgift_3():

    print("welcome to the Euro ---> Sek converter\n")
    euro = float(input("How much Euro do you want to convert to Sek?\n"))

    # making it changable
    coversion_rate = 11.2

    sek = euro*coversion_rate
    print(f"\n{euro:.2f} euro is equal to {sek:.2f} sek")


def Uppgift_4():
    x = 10
    y = 5

    sum = x + y
    difference = x - y
    product = x * y
    division = x / y

    print(f"x = {x}\ny = {y}")
    print(f"sum: {sum},\ndifference: {difference},\nproduct: {product}")
    print("Division: %.2f" % division)
    print("Division: {:.2f}".format(division))
    print(f"Division: {division:.2f}")


def Uppgift_5():
    num1 = float(input("Say a number\n"))
    num2 = float(input("Say another number\n"))

    if num1 == num2:
        print("They are the same!")
    elif num1 > num2:
        print("the first is bigger!")
    else:
        print("the second is bigger!")

def Uppgift_6():
    print("I will decide if your integer is even or odd!\n")
    num = int(input("Enter an integer\n"))

    if num % 2 == 0:
        print("Your int is even!")
    else:
        print("Your int is odd!")

def Uppgift_7():
    #Jag skippar pseudokoden och skriver riktig kod istället

    num = int(input("Give me a number, I will make chaos with it\n"))

    result = (((num*2)+8)/2)-4
    print(f"according to my algorithm, your number is now {result}")

def Uppgift_8():
    
    odd_sum = 0

    for i in range(1,51):
        if i % 2 == 0:
            exit
        else:
            odd_sum+=i

    print(f"The sum of all odd numbers between 1 and 50 is: {odd_sum}")
            
def Uppgift_9():
    #ursäkta det avslappnade språket, jag är trött

    age = int(input("Yooo, hur gammal är du?\n"))

    if age <= 3:
        print("Gratis för dig!!!")
    elif age > 3 and age <= 12:
        print("Barnbiljett för dig")
    elif age > 12 and age <= 64:
        print("Vuxenbiljett för dig")
    else:
        print("Pensionärbiljett för dig")

# Do this again with loop
def Uppgift_10():
    print("Welcome to points -> stars\n")
    points = int(input("how many points? (out of 5)\n"))

    if points == 1:
        print("*")
    elif points == 2:
        print("**")
    elif points == 3:
        print("***")
    elif points == 4:
        print("****")
    elif points == 5:
        print("*****")
    else:
        print("Try again, only 1-5")

def Upgift_11():
    



# Kör vilken uppgift du vill
os.system("cls")
# print("@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@")
Uppgift_11()
