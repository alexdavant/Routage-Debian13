# Routage Debian 13

1. **Créez un nouveau fichier de configuration :**

```bash
    sudo nano /etc/sysctl.d/99-routing.conf
```

_(Le préfixe `99-` assure que ce fichier est lu en dernier et qu'il aura la priorité)._

2. **Ajoutez la ligne suivante à l'intérieur :**

```
    net.ipv4.ip_forward=1
```

3. **Appliquez la configuration immédiatement :**

```bash
    sudo sysctl --system
```

Cette commande va scanner tous les répertoires de configuration (dont celui que vous venez de créer) et charger les paramètres.

4. **Activer le routage :**

```bash
	sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```
eth0 correspond à l'interface connectée à internet