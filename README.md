import math

def calculer_pliage(cote_a, cote_b, epaisseur, rayon_interieur, angle_degres, facteur_k=0.33):
    """
    Calcule la longueur à plat de la tôle et la perte au pli (0° à 180°).
    """
    if angle_degres <= 0 or angle_degres >= 180:
        return "L'angle doit être strictement compris entre 0° et 180°."
    
    # Conversion de l'angle
    angle_pliage_rad = math.radians(180 - angle_degres)
    
    # Calculs de la fibre neutre et des retraits
    rayon_neutre = rayon_interieur + (facteur_k * epaisseur)
    longueur_arc = angle_pliage_rad * rayon_neutre
    retrait_tangente = (rayon_interieur + epaisseur) * math.tan(angle_pliage_rad / 2)
    
    # Longueur totale à plat
    partie_droite_a = cote_a - retrait_tangente
    partie_droite_b = cote_b - retrait_tangente
    longueur_plat = partie_droite_a + partie_droite_b + longueur_arc
    perte_au_pli = (cote_a + cote_b) - longueur_plat
    
    return {
        "longueur_plat": round(longueur_plat, 2),
        "perte_au_pli": round(perte_au_pli, 2)
    }

# Exemple
res = calculer_pliage(cote_a=50, cote_b=50, epaisseur=2.0, rayon_interieur=1.5, angle_degres=90)
print(f"Longueur à plat : {res['longueur_plat']} mm")
