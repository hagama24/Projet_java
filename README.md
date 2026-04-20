from dataclasses import dataclass, field
from datetime import date
from typing import List, Optional


@dataclass
class Animal:
    animal_id: int
    name: str
    age: int
    gender: str
    health_status: str
    price: float

    def info(self):
        return f"ID={self.animal_id} | الاسم={self.name} | العمر={self.age} | الجنس={self.gender} | الصحة={self.health_status} | السعر={self.price}"

    def animal_type(self):
        return "Animal"


@dataclass
class Cow(Animal):
    milk_liters_per_day: float = 0.0

    def animal_type(self):
        return "Cow"

    def info(self):
        return super().info() + f" | الحليب/يوم={self.milk_liters_per_day}"


@dataclass
class Sheep(Animal):
    wool_kg_per_year: float = 0.0

    def animal_type(self):
        return "Sheep"

    def info(self):
        return super().info() + f" | الصوف/سنة={self.wool_kg_per_year}"


@dataclass
class Goat(Animal):
    special_note: str = ""

    def animal_type(self):
        return "Goat"

    def info(self):
        return super().info() + f" | ملاحظة={self.special_note}"


@dataclass
class Employee:
    emp_id: int
    name: str
    role: str
    salary: float

    def info(self):
        return f"ID={self.emp_id} | الاسم={self.name} | الوظيفة={self.role} | الراتب={self.salary}"


@dataclass
class Veterinarian(Employee):
    license_number: str = ""

    def info(self):
        return super().info() + f" | رقم الرخصة={self.license_number}"


@dataclass
class FeedStock:
    feed_id: int
    feed_name: str
    quantity: float
    unit: str
    unit_price: float

    def total_value(self):
        return self.quantity * self.unit_price

    def info(self):
        return f"ID={self.feed_id} | النوع={self.feed_name} | الكمية={self.quantity} {self.unit} | سعر الوحدة={self.unit_price} | القيمة={self.total_value()}"


@dataclass
class VeterinaryVisit:
    visit_date: str
    vet_name: str
    animal_id: int
    diagnosis: str
    treatment: str

    def info(self):
        return f"التاريخ={self.visit_date} | الطبيب={self.vet_name} | الحيوان={self.animal_id} | التشخيص={self.diagnosis} | العلاج={self.treatment}"


@dataclass
class Transaction:
    trans_date: str
    trans_type: str
    animal_id: int
    amount: float
    note: str

    def info(self):
        return f"التاريخ={self.trans_date} | النوع={self.trans_type} | الحيوان={self.animal_id} | المبلغ={self.amount} | الملاحظة={self.note}"


@dataclass
class Farm:
    name: str
    animals: List[Animal] = field(default_factory=list)
    employees: List[Employee] = field(default_factory=list)
    feeds: List[FeedStock] = field(default_factory=list)
    visits: List[VeterinaryVisit] = field(default_factory=list)
    transactions: List[Transaction] = field(default_factory=list)

    def add_animal(self, animal):
        self.animals.append(animal)

    def add_employee(self, employee):
        self.employees.append(employee)

    def add_feed(self, feed):
        self.feeds.append(feed)

    def add_visit(self, visit):
        self.visits.append(visit)

    def add_transaction(self, transaction):
        self.transactions.append(transaction)

    def find_animal(self, animal_id):
        for animal in self.animals:
            if animal.animal_id == animal_id:
                return animal
        return None

    def remove_animal(self, animal_id):
        animal = self.find_animal(animal_id)
        if animal:
            self.animals.remove(animal)
            return True
        return False

    def total_feed_value(self):
        return sum(feed.total_value() for feed in self.feeds)

    def animals_by_type(self):
        result = {}
        for animal in self.animals:
            t = animal.animal_type()
            result[t] = result.get(t, 0) + 1
        return result

    def report(self):
        print("\n" + "=" * 70)
        print(f"تقرير شامل للمزرعة: {self.name}")
        print("=" * 70)

        print(f"\nعدد الحيوانات: {len(self.animals)}")
        for a in self.animals:
            print(a.info())

        print(f"\nعدد الموظفين: {len(self.employees)}")
        for e in self.employees:
            print(e.info())

        print(f"\nمخزون الأعلاف: {len(self.feeds)}")
        for f in self.feeds:
            print(f.info())

        print(f"\nإجمالي قيمة الأعلاف: {self.total_feed_value()}")

        print(f"\nالزيارات البيطرية: {len(self.visits)}")
        for v in self.visits:
            print(v.info())

        print(f"\nالمعاملات: {len(self.transactions)}")
        for t in self.transactions:
            print(t.info())

        print("\nتوزيع الحيوانات حسب النوع:")
        for k, v in self.animals_by_type().items():
            print(f"- {k}: {v}")

        print("=" * 70 + "\n")


def sample_data(farm):
    farm.add_employee(Employee(1, "أحمد", "عامل", 35000))
    farm.add_employee(Employee(2, "سعيد", "مشرف", 50000))
    farm.add_employee(Veterinarian(3, "محمد", "بيطري", 65000, "VET-2026-01"))

    farm.add_animal(Cow(101, "بقرة-1", 4, "أنثى", "جيدة", 180000, 12.5))
    farm.add_animal(Cow(102, "بقرة-2", 3, "أنثى", "جيدة", 175000, 10.2))
    farm.add_animal(Sheep(103, "خروف-1", 2, "ذكر", "متوسطة", 45000, 3.8))
    farm.add_animal(Goat(104, "ماعز-1", 1, "أنثى", "جيدة", 38000, "سريع النمو"))

    farm.add_feed(FeedStock(1, "شعير", 1200, "كغ", 45))
    farm.add_feed(FeedStock(2, "تبن", 800, "كغ", 25))
    farm.add_feed(FeedStock(3, "ذرة", 600, "كغ", 50))

    farm.add_visit(VeterinaryVisit("2026-04-20", "د. محمد", 101, "فحص عام", "لا يوجد علاج"))
    farm.add_visit(VeterinaryVisit("2026-04-20", "د. محمد", 103, "طفيليات", "دواء مضاد للطفيليات"))

    farm.add_transaction(Transaction("2026-04-19", "شراء", 104, 38000, "شراء ماعز جديد"))
    farm.add_transaction(Transaction("2026-04-20", "بيع", 103, 45000, "بيع خروف"))


def menu():
    farm = Farm("مزرعة المواشي المتطورة")
    sample_data(farm)

    while True:
        print("===== نظام إدارة مزرعة تربية المواشي =====")
        print("1. عرض التقرير الكامل")
        print("2. عرض الحيوانات")
        print("3. إضافة حيوان")
        print("4. حذف حيوان")
        print("5. البحث عن حيوان")
        print("6. عرض الموظفين")
        print("7. عرض الأعلاف")
        print("8. عرض الزيارات البيطرية")
        print("9. عرض المعاملات")
        print("0. خروج")

        choice = input("اختر: ").strip()

        if choice == "1":
            farm.report()

        elif choice == "2":
            print("\n--- الحيوانات ---")
            for a in farm.animals:
                print(a.info())
            print()

        elif choice == "3":
            print("\nاختر النوع:")
            print("1. Cow")
            print("2. Sheep")
            print("3. Goat")
            t = input("الاختيار: ").strip()

            animal_id = int(input("الرقم التعريفي: "))
            name = input("الاسم: ")
            age = int(input("العمر: "))
            gender = input("الجنس: ")
            health_status = input("الحالة الصحية: ")
            price = float(input("السعر: "))

            if t == "1":
                milk = float(input("كمية الحليب اليومية: "))
                farm.add_animal(Cow(animal_id, name, age, gender, health_status, price, milk))
            elif t == "2":
                wool = float(input("كمية الصوف السنوية: "))
                farm.add_animal(Sheep(animal_id, name, age, gender, health_status, price, wool))
            elif t == "3":
                note = input("ملاحظة خاصة: ")
                farm.add_animal(Goat(animal_id, name, age, gender, health_status, price, note))
            else:
                print("نوع غير صحيح")

        elif choice == "4":
            animal_id = int(input("أدخل ID الحيوان للحذف: "))
            if farm.remove_animal(animal_id):
                print("تم الحذف بنجاح")
            else:
                print("الحيوان غير موجود")

        elif choice == "5":
            animal_id = int(input("أدخل ID الحيوان للبحث: "))
            animal = farm.find_animal(animal_id)
            if animal:
                print(animal.info())
            else:
                print("الحيوان غير موجود")

        elif choice == "6":
            print("\n--- الموظفون ---")
            for e in farm.employees:
                print(e.info())
            print()

        elif choice == "7":
            print("\n--- الأعلاف ---")
            for f in farm.feeds:
                print(f.info())
            print()

        elif choice == "8":
            print("\n--- الزيارات البيطرية ---")
            for v in farm.visits:
                print(v.info())
            print()

        elif choice == "9":
            print("\n--- المعاملات ---")
            for t in farm.transactions:
                print(t.info())
            print()

        elif choice == "0":
            print("تم الخروج من النظام")
            break

        else:
            print("اختيار غير صحيح")


if __name__ == "__main__":
    menu()
