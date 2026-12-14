# SoukConnect

Plateforme SaaS de vente en ligne pour les coopératives d'artisans marocains.  
Projet fil rouge du module M114 — Développement web et génie logiciel (INNIA, Settat).

## Binôme

| Nom | Compte GitHub | Rôle au TP1 |
|---|---|---|
| Prénom NOM | @compte1 | pilote |
| Prénom NOM | @compte2 | copilote |

Organisation : nous travaillons en binôme pilote / copilote. Le pilote tient le clavier et
commite ; le copilote relit, anticipe les erreurs et vérifie la grille du TP. Les rôles
s'inversent à chaque étape importante, et toute modification de `main` passe par une
pull request relue et approuvée par l'autre membre du binôme.

## Installer le projet

```bash
git clone https://github.com/<compte>/soukconnect.git
cd soukconnect
python -m venv .venv
# Windows (PowerShell) : .venv\Scripts\Activate.ps1
# Linux / macOS        : source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Lancer les tests

```bash
python -m pytest
```

## Structure du dépôt

- `soukconnect/` : code de l'application (paquet Python)
- `tests/` : tests automatisés (pytest)
- `web/` : pages web (ateliers A1 à A3, interface du TP8)
- `docs/` : conception, mesures, documentation
- `mesures/` : scripts de mesure de performance (TP4, TP5)
- `IA.md` : journal d'utilisation de l'IA

## Avancement

- [x] TP1 — Environnement et Git
- [ ] TP2 — Modèle objet
- [ ] TP3 — Héritage et interfaces
- [ ] TP4 — Structures linéaires
- [ ] TP5 — Arbres et complexité
- [ ] TP6 — Tests et qualité
- [ ] TP7 — Travail collaboratif
- [ ] TP8 — API web et volet IA
