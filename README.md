# pyton_lab3_operation.py
a = 15
b = 4
print(f"{a} + {b} = {a + b}")
print(f"{a} - {b} = {a - b}")
print(f"{a} * {b} = {a * b}")
print(f"{a} / {b} = {a / b}")
print(f"{a} // {b} = {a // b}")
print(f"{a} % {b} = {a % b}")
print(f"{a} * {b} = {a * b}")

python
x = 20
y = 15

print(x == y)  # False
print(x != y)  # True
print(x < y)   # False
print(x >= y)  # True


 
python
age = 22
permis = True
casier_vierge = False

peut_conduire = (age >= 18) and permis
print(peut_conduire)

peut_louer_voiture = (age >= 21) or (permis and casier_vierge)
print(peut_louer_voiture)

sanction = not casier_vierge
print(sanction)



python
try:
    prix_initial = float(input("Prix du produit (€) : "))
except ValueError:
    print("Saisie invalide pour le prix.")
    exit(1)

statut = input("Êtes-vous étudiant ? (o/n) ").strip().lower()
fidelite_input = input("Fidélité (en années) : ").strip()

try:
    fidelite = int(fidelite_input)
except ValueError:
    print("Saisie invalide pour la fidélité.")
    exit(1)

reduction = 0.0

if statut == "o":
    reduction += prix_initial * 0.10

if fidelite >= 5:
    reduction += prix_initial * 0.15

if prix_initial > 100:
    reduction += 5.0

prix_final = prix_initial - reduction

if prix_final < 0:
    prix_final = 0.0

print(f"Réduction totale : {reduction:.2f} €")
print(f"Prix final : {prix_final:.2f} €")
```[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span)[span_16](start_span)[span_16](end_span)
