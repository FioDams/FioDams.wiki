Les principes SOLID sont un ensemble de cinq principes de conception orientée objet qui visent à rendre les logiciels plus compréhensibles, flexibles et maintenables. Voici une explication détaillée de chaque principe, accompagnée d'exemples en Python :

1. S - Single Responsibility Principle (Principe de Responsabilité Unique)

Ce principe stipule qu'une classe ne devrait avoir qu'une seule raison de changer, c'est-à-dire qu'elle ne devrait avoir qu'une seule responsabilité.

Exemple :

**File: /src/user_management.py**
```python
# Mauvais exemple (violation du SRP)
class User:
    def __init__(self, name):
        self.name = name

    def get_name(self):
        return self.name

    def save(self):
        # Code pour sauvegarder l'utilisateur dans la base de données
        pass

    def send_email(self, message):
        # Code pour envoyer un email à l'utilisateur
        pass

# Bon exemple (respect du SRP)
class User:
    def __init__(self, name):
        self.name = name

    def get_name(self):
        return self.name

class UserDB:
    @staticmethod
    def save(user):
        # Code pour sauvegarder l'utilisateur dans la base de données
        pass

class EmailService:
    @staticmethod
    def send_email(user, message):
        # Code pour envoyer un email à l'utilisateur
        pass
```

2. O - Open/Closed Principle (Principe Ouvert/Fermé)

Les entités logicielles (classes, modules, fonctions, etc.) doivent être ouvertes à l'extension, mais fermées à la modification.

Exemple :

**File: /src/shape_calculator.py**
```python
from abc import ABC, abstractmethod

# Bon exemple (respect de l'OCP)
class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.14 * self.radius ** 2

class AreaCalculator:
    def calculate_area(self, shapes):
        return sum(shape.area() for shape in shapes)

# Pour ajouter une nouvelle forme, il suffit de créer une nouvelle classe
# sans modifier le code existant
class Triangle(Shape):
    def __init__(self, base, height):
        self.base = base
        self.height = height

    def area(self):
        return 0.5 * self.base * self.height
```

3. L - Liskov Substitution Principle (Principe de Substitution de Liskov)

Les objets d'une superclasse doivent pouvoir être remplacés par des objets de ses sous-classes sans affecter la correction du programme.

Exemple :

**File: /src/bird_simulation.py**
```python
# Mauvais exemple (violation du LSP)
class Bird:
    def fly(self):
        pass

class Ostrich(Bird):
    def fly(self):
        raise Exception("Je ne peux pas voler!")

# Bon exemple (respect du LSP)
class Animal:
    def move(self):
        pass

class FlyingBird(Animal):
    def move(self):
        print("Je vole")

class NonFlyingBird(Animal):
    def move(self):
        print("Je marche")

def animal_movement(animal):
    animal.move()

# Ces deux appels fonctionnent sans problème
animal_movement(FlyingBird())
animal_movement(NonFlyingBird())
```

4. I - Interface Segregation Principle (Principe de Ségrégation des Interfaces)

Les clients ne devraient pas être forcés de dépendre d'interfaces qu'ils n'utilisent pas.

Exemple :

**File: /src/worker_interfaces.py**
```python
from abc import ABC, abstractmethod

# Mauvais exemple (violation de l'ISP)
class Worker(ABC):
    @abstractmethod
    def work(self):
        pass

    @abstractmethod
    def eat(self):
        pass

# Bon exemple (respect de l'ISP)
class Workable(ABC):
    @abstractmethod
    def work(self):
        pass

class Eatable(ABC):
    @abstractmethod
    def eat(self):
        pass

class Human(Workable, Eatable):
    def work(self):
        print("Working")

    def eat(self):
        print("Eating")

class Robot(Workable):
    def work(self):
        print("Working")
```

5. D - Dependency Inversion Principle (Principe d'Inversion des Dépendances)

Les modules de haut niveau ne devraient pas dépendre des modules de bas niveau. Les deux devraient dépendre d'abstractions. Les abstractions ne devraient pas dépendre des détails. Les détails devraient dépendre des abstractions.

Exemple :

**File: /src/notification_system.py**
```python
from abc import ABC, abstractmethod

# Bon exemple (respect du DIP)
class NotificationSender(ABC):
    @abstractmethod
    def send(self, message):
        pass

class EmailNotification(NotificationSender):
    def send(self, message):
        print(f"Sending email: {message}")

class SMSNotification(NotificationSender):
    def send(self, message):
        print(f"Sending SMS: {message}")

class NotificationManager:
    def __init__(self, sender: NotificationSender):
        self.sender = sender

    def send_notification(self, message):
        self.sender.send(message)

# Utilisation
email_sender = EmailNotification()
sms_sender = SMSNotification()

manager1 = NotificationManager(email_sender)
manager1.send_notification("Hello via email")

manager2 = NotificationManager(sms_sender)
manager2.send_notification("Hello via SMS")
```

En appliquant ces principes SOLID, vous pouvez créer des systèmes plus modulaires, plus faciles à maintenir et à étendre. Chaque principe aborde un aspect spécifique de la conception logicielle, et ensemble, ils fournissent un cadre solide pour créer des architectures logicielles robustes et flexibles.