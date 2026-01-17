# lab6_listes_avance.py

# --- Données initiales ---
notes = [12, 9, 15, 8, 17, 13, 19, 10]

# --- Sécurité : Vérification
if not notes:
    print("Aucune note à traiter.")
    exit()

# --- 1. Calcul de la moyenne initiale ---
total = 0
nb_notes = len(notes)

for note in notes:
    total += note

moyenne_initiale = total / nb_notes
print(f"Moyenne initiale : {moyenne_initiale:.2f}")

# --- 2. Application du bonus (+1, max 20) ---
# Utilisation d'une list comprehension
notes_bonus = [min(note + 1, 20) for note in notes]
print("Notes après bonus :", notes_bonus)

# --- 3. Filtrage des notes validées (seuil = 12) ---
seuil = 12
notes_valides = [note for note in notes if note >= seuil]
print(f"Notes ≥ {seuil} : {notes_valides}")

# --- 4. Génération du rapport détaillé ---
moyenne_bonus = sum(notes_bonus) / len(notes_bonus)

lignes = []
lignes.append("=== Rapport des notes ===")
lignes.append(f"Nombre d'étudiants : {nb_notes}")
lignes.append(f"Notes originales   : {notes}")
lignes.append(f"Notes après bonus  : {notes_bonus}")
lignes.append(f"Moyenne initiale   : {moyenne_initiale:.2f}")
lignes.append(f"Moyenne après bonus: {moyenne_bonus:.2f}")
lignes.append(f"Notes ≥ {seuil}      : {notes_valides} (soit {len(notes_valides)} étudiants)")

# Top 3 des notes (Amélioration)
top_3 = sorted(notes_bonus, reverse=True)[:3]
lignes.append(f"Top 3 des notes (avec bonus) : {top_3}")

lignes.append("\nDétails par étudiant :")

# Parcours avec enumerate pour le formatage propre
for index, note in enumerate(notes, start=1):
    bonus = notes_bonus[index - 1]
    # :02d pour le numéro (01, 02...), :>5.2f pour aligner les notes à droite
    lignes.append(f"  Étudiant {index:02d} — note {note:>5.2f} → bonus {bonus:>5.2f}")

# Fusionner toutes les lignes avec un saut de ligne
rapport = "\n".join(lignes)

# Affichage final
print("\n" + rapport)

# --- 5. Sauvegarde dans un fichier ---
try:
    with open("rapport_notes.txt", "w", encoding="utf-8") as f:
        f.write(rapport)
    print("\n[Système] Le rapport a été sauvegardé dans 'rapport_notes.txt'.")
except Exception as e:
    print(f"\n[Erreur] Impossible d'écrire le fichier : {e}")
