# 06 - Analyse de vulnérabilités

Dépôt pédagogique — BTS CIEL

## Contenu

- 📝 `apport-de-connaissance/` → cours théorique
- 🖼️ `exemples/` → rapports Nmap et Metasploit (usage éthique)
- ✏️ `exercices/` → exercice guidé + mise en situation
- 🐳 `environnement/` → configuration Docker (Kali + Metasploitable)

## Prérequis étudiants

- Modules 01, 03 recommandés
- Notions de services réseau (SSH, HTTP, FTP…)

## Lancer l'environnement

```bash
cd environnement/
docker compose up -d
# Kali : docker exec -it kali-vuln bash
# Cible : Metasploitable2 sur http://localhost:8888
```

## Avertissement éthique

Les techniques présentées dans ce module sont à usage **strictement pédagogique**.
Leur utilisation sur des systèmes sans autorisation explicite est **illégale** (loi Godfrain — art. 323-1 du Code pénal).

## Progression

- [ ] Lire l'apport de connaissance
- [ ] Réaliser les scans sur l'environnement isolé
- [ ] Réaliser l'exercice guidé
- [ ] Réaliser la mise en situation
