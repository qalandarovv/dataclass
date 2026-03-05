# dataclass
from dataclasses import dataclass
##1
from dataclasses import dataclass

@dataclass
class Talaba:
    ism: str
    yosh: int
    kurs: int

t1 = Talaba("Ali", 19, 2)
print(t1)


##2
from dataclasses import dataclass

@dataclass
class Kitob:
    nomi: str
    muallif: str
    sahifa_soni: int

k1 = Kitob("O'tkan kunlar", "Abdulla Qodiriy", 300)
print(k1)

#3
from dataclasses import dataclass

@dataclass
class Telefon:
    brand: str
    model: str
    narx: int

t1 = Telefon("Samsung", "A15", 250)
print(t1)

# 4-masala: Avtomobil
@dataclass
class Avtomobil:
    marka: str
    rang: str
    yil: int

avto = Avtomobil("Chevrolet", "oq", 2022)
print(avto)


# 5-masala: Shahar
@dataclass
class Shahar:
    nomi: str
    davlat: str
    aholi: int

shahar = Shahar("Toshkent", "O'zbekiston", 3000000)
print(shahar)


# 6-masala: Kompyuter
@dataclass
class Kompyuter:
    protsessor: str
    ram: int
    xotira: int

komp = Kompyuter("Intel i5", 8, 512)
print(komp)


# 7-masala: Film
@dataclass
class Film:
    nomi: str
    janr: str
    yil: int

film = Film("Titanic", "Drama", 1997)
print(film)


# 8-masala: Bank hisob raqami
@dataclass
class Hisob:
    ism: str
    hisob_raqam: int
    balans: float

hisob = Hisob("Ali", 123456

##9
from dataclasses import dataclass

@dataclass
class Oqituvchi:
    ism: str
    fan: str
    tajriba_yili: int

o1 = Oqituvchi("Karimov", "Matematika", 10)
print(o1)


##10
from dataclasses import dataclass

@dataclass
class Mahsulot:
    nomi: str
    narx: int
    miqdor: int

m1 = Mahsulot("Olma", 5000, 20)
print(m1)











