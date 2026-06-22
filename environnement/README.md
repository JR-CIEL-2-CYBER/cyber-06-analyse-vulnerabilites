# Environnement — 06 Analyse de vulnérabilités

## Matériel requis

| Ressource | Version minimale | Obligatoire |
|-----------|-----------------|-------------|
| Docker Desktop | 4.x | Oui |
| 6 Go de RAM disponibles | — | Oui (Metasploit est gourmand) |
| 10 Go d'espace disque | — | Oui |

## Architecture

```
kali-vuln (172.20.0.10)        ← machine attaquante (Metasploit, Nmap, Nikto)
metasploitable-vuln (172.20.0.3) ← machine cible (Metasploitable2 — volontairement vulnérable)
```

## Lancer l'environnement

```bash
cd environnement/
docker compose up -d

# Attendre 2-3 minutes que Metasploit s'initialise
docker logs kali-vuln -f

# Se connecter
docker exec -it kali-vuln bash
```

## Premier lancement de Metasploit

```bash
# Dans kali-vuln
msfconsole
# Première connexion peut prendre 1-2 minutes
```

## Outils disponibles

- `metasploit-framework` (msfconsole) — framework de pentest
- `nmap` + scripts NSE — scan de vulnérabilités
- `nikto` — scanner web
- `searchsploit` — base de données d'exploits offline

## Arrêter l'environnement

```bash
docker compose down
```
