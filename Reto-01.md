### (1)
```python
def operaciones_basicas():
    operacion = (input("Digite el caracter de la operación que desea realizar (+, -, *, /): "))
    num1 = int(input("Digite el primer número: "))
    num2 = int(input("Digite el segundo número: "))
    if operacion == '+':
        return num1 + num2
    elif operacion == '-':
        return num1 - num2
    elif operacion == '*':
        return num1 * num2
    elif operacion == '/':
        if num2 != 0:
            return num1 / num2
        else:
            return "Error: División por cero"
    else:
        return "Operación no válida"

result = operaciones_basicas()
print(f"El resultado es: {result}")
```
### (2)
```python
def es_palindromo(palabra):
    longitud = len(palabra)
    for i in range(longitud // 2):
        if palabra[i] != palabra[longitud - i - 1]:
            return False
    return True

palabra = input("Digite la palabra que desea verificar si es palíndromo: ")
result = es_palindromo(palabra)
print(f"Es palindromo: {result}")
```
### (3)
```python
def es_primo(n):
    if n < 2:
        return None
    for i in range(2,int(n**0.5)+1):
        if (n%i==0):
            return None
    return n

nums = input("Digite el arreglo de números enteros (separandolos por ','): ")
nums = [int(num) for num in nums.split(',')]
primos = []
for i in range(len(nums)):
    primos.append(es_primo(nums[i]))
print(f"Los números primos son: {primos}")
```
### (4)
```python
def suma_mayor(lista):
    if len(lista) < 2:
        return None  # No hay suficientes elementos para comparar

    Suma = lista[0] + lista[1]
    for i in range(1, len(lista) - 1):
        suma = lista[i] + lista[i + 1]
        if suma > Suma:
            Suma = suma
    return Suma

lista = input("Digite el arreglo de números enteros (separandolos por ','): ")
nums = [int(num) for num in lista.split(',')]
print(f"La mayor suma entre dos elementos consecutivos es: {suma_mayor(nums)}")
```
### (5)
```python
def suma_mayor(lista):
    if len(lista) < 2:
        return None  # No hay suficientes elementos para comparar

    Suma = lista[0] + lista[1]
    for i in range(1, len(lista) - 1):
        suma = lista[i] + lista[i + 1]
        if suma > Suma:
            Suma = suma
    return Suma

lista = input("Digite el arreglo de números enteros (separandolos por ','): ")
nums = [int(num) for num in lista.split(',')]
print(f"La mayor suma entre dos elementos consecutivos es: {suma_mayor(nums)}")
```