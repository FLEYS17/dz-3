# dz-3
import inspect
import color
from colorama import init
init()
print(inspect.ismodule(init))
print(inspect.isclass(init))
print(inspect.isfunction(init))
print(inspect.signature(init))
print(init.__doc__)

print("Главная фишка и назначение библеотеки colorama кастомизация текста(изменение цветов и т.д)")
