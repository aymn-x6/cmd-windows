# cmd-windows
# Commandes Windows (CMD / PowerShell)

---

# Commandes de base – CMD

## 1. Afficher le contenu d'un dossier
```cmd
dir
```

## 2. Se déplacer dans un dossier
```cmd
cd nom_du_dossier
```

## 3. Remonter d'un niveau
```cmd
cd ..
```

## 4. Afficher le répertoire courant
```cmd
cd
```

## 5. Créer un dossier
```cmd
mkdir nom_du_dossier
```

## 6. Supprimer un dossier vide
```cmd
rmdir nom_du_dossier
```

## 7. Supprimer un dossier et son contenu
```cmd
rmdir /s /q nom_du_dossier
```

## 8. Créer un fichier vide
```cmd
type nul > fichier.txt
```

## 9. Afficher le contenu d'un fichier
```cmd
type fichier.txt
```

## 10. Copier un fichier
```cmd
copy source.txt destination.txt
```

## 11. Déplacer / Renommer un fichier
```cmd
move ancien.txt nouveau.txt
```

## 12. Supprimer un fichier
```cmd
del fichier.txt
```

## 13. Effacer l'écran du terminal
```cmd
cls
```

## 14. Afficher l'aide d'une commande
```cmd
commande /?
```

## 15. Lister les processus en cours
```cmd
tasklist
```

## 16. Arrêter un processus
```cmd
taskkill /PID numero_pid /F
```

## 17. Afficher les informations réseau
```cmd
ipconfig
```

## 18. Tester la connectivité réseau
```cmd
ping google.com
```

## 19. Afficher l'espace disque
```cmd
wmic logicaldisk get size,freespace,caption
```

## 20. Redémarrer le système
```cmd
shutdown /r /t 0
```

---

# Création d'utilisateur – Windows

## 1. Créer un nouvel utilisateur local
```cmd
net user nom_utilisateur mot_de_passe /add
```

## 2. Créer un utilisateur sans mot de passe
```cmd
net user nom_utilisateur /add
```

## 3. Définir ou changer le mot de passe
```cmd
net user nom_utilisateur nouveau_mot_de_passe
```

## 4. Supprimer un utilisateur
```cmd
net user nom_utilisateur /delete
```

## 5. Lister tous les utilisateurs locaux
```cmd
net user
```

## 6. Ajouter un utilisateur au groupe Administrateurs
```cmd
net localgroup Administrateurs nom_utilisateur /add
```

## 7. Ajouter un utilisateur à un groupe local
```cmd
net localgroup nom_groupe nom_utilisateur /add
```

## 8. Retirer un utilisateur d'un groupe
```cmd
net localgroup nom_groupe nom_utilisateur /delete
```

## 9. Afficher les informations d'un utilisateur
```cmd
net user nom_utilisateur
```

## 10. Activer ou désactiver un compte utilisateur
```cmd
net user nom_utilisateur /active:yes
net user nom_utilisateur /active:no
```

## 11. Créer un utilisateur via PowerShell
```powershell
New-LocalUser -Name "nom_utilisateur" -Password (ConvertTo-SecureString "mot_de_passe" -AsPlainText -Force)
```

## 12. Lister les groupes locaux
```cmd
net localgroup
```

---



# Chemins importants – Windows

| Chemin                    | Description                       |
|---------------------------|-----------------------------------|
| `C:\`                     | Racine du disque système          |
| `C:\Users\`               | Répertoires personnels            |
| `C:\Windows\`             | Fichiers système Windows          |
| `C:\Program Files\`       | Applications installées (64 bits) |
| `C:\Program Files (x86)\` | Applications installées (32 bits) |
| `C:\Windows\System32\`    | Fichiers système critiques        |
| `C:\Temp\`                | Fichiers temporaires              |

## Naviguer vers un chemin absolu
```cmd
cd C:\Users\nom_utilisateur\Documents
```

## Afficher le répertoire courant
```cmd
cd
```
