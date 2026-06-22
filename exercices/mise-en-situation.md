# Mise en situation — Pentest d'un serveur exposé

## Contexte

Tu es engagé comme pentesteur par la société **InfraNet** pour tester la sécurité d'un serveur Linux qui sera prochainement exposé sur Internet. Le contrat de prestation est signé et le périmètre est clairement défini : **uniquement le conteneur Metasploitable fourni**.

## Objectif

Réaliser un **pentest complet** et remettre un rapport professionnel identifiant toutes les vulnérabilités exploitables.

## Phases

### Phase 1 — Reconnaissance (30 min)

```bash
# Scan complet
nmap -sV -sC -O -p- --script vuln 172.20.0.3 -oN recon_complète.txt

# Résumé des services
nmap -sV 172.20.0.3
```

Note **tous** les services ouverts avec leurs versions.

### Phase 2 — Recherche de vulnérabilités (30 min)

Pour chaque service découvert :

```bash
# Rechercher des exploits
searchsploit [service] [version]

# Tester les credentials par défaut
nmap --script auth 172.20.0.3
```

Construis un **tableau de vulnérabilités** :

| Service | Version | CVE | CVSS | Exploitable ? |
|---------|---------|-----|------|---------------|
| | | | | |

### Phase 3 — Exploitation (40 min)

Exploite **au minimum 2 vulnérabilités différentes** avec Metasploit.

Pour chaque exploitation réussie :
- Note le module Metasploit utilisé
- Capture le résultat de `whoami` et `id`
- Note les fichiers/données accessibles

```bash
# Exemples de modules à tester sur Metasploitable
search vsftpd
search distcc
search unreal ircd
search postgres
```

### Phase 4 — Rapport de pentest (40 min)

Structure requise :

**1. Résumé exécutif** (1 page, sans jargon)
- Périmètre, dates, résultat global
- Niveau de risque : CRITIQUE / ÉLEVÉ / MOYEN / FAIBLE

**2. Résultats détaillés** (une fiche par vulnérabilité exploitée)
```
Titre
CVE / CVSS
Vecteur d'attaque
Étapes de reproduction (pas à pas)
Preuve d'exploitation
Impact (accès obtenu, données exposées)
Correction recommandée
```

**3. Plan de remédiation priorisé**
| Priorité | Vulnérabilité | Action | Délai |
|----------|---------------|--------|-------|

**4. Conclusion et recommandations générales**

## Critères d'évaluation

| Critère | Points |
|---------|--------|
| Exhaustivité de la reconnaissance | /3 |
| Pertinence du tableau de vulnérabilités | /3 |
| Exploitations réussies (minimum 2) | /6 |
| Qualité du rapport (structure, clarté) | /5 |
| Recommandations réalistes | /3 |
| **Total** | **/20** |

---

La correction est disponible auprès de ton enseignant.
