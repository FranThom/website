---
layout: default
title: Kubernetes
parent: Mise à niveau
nav_order: 4
translated_from: fa2d66055d3b9129c2c23753cd54bd4f646cb3ad
---

# Kubernetes
{: .no_toc }

Mettre à niveau une installation faite avec le chart Helm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Chaque version du chart déploie une version d'AnsibleForms. Une mise à niveau installe une version plus récente du chart avec vos valeurs existantes ; les données des volumes persistants sont conservées. Une mise à niveau qui ne change rien laisse les pods intacts.

---

## Avant la mise à niveau

Préparez la mise à niveau pour pouvoir revenir en arrière si quelque chose se passe mal :

* **Faites une sauvegarde** sous **Paramètres → Sauvegardes**. La nouvelle version met à niveau le schéma de la base de données à son premier démarrage.
* **Lisez le [changelog](../changelog)** des versions entre la vôtre et la nouvelle.
* **Vous passez à une nouvelle version majeure ?** Suivez d'abord [Passer à la v7](../upgrade-7.html).
* **Lisez le [changelog](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) du chart** pour les changements des valeurs.
* **Avec des identifiants générés** (`secrets.generate`), sauvegardez le Secret `<release>-secrets` : `ENCRYPTION_SECRET` ne peut pas être récupéré.
* **Vous venez de la 7.2 ?** Le runner du pod serveur change de mode : voir [De la 7.2 à la 7.3](#from-72-to-73).
* **Vous venez de la 7.8 ?** Le runner exécute chaque job dans son propre pod : voir [De la 7.8 à la 7.9](#from-78-to-79).

---

## De la 7.2 à la 7.3

Le chart 7.3.0 sort le runner placé à côté de l'application, le runner Node jusqu'au chart 7.9.0, du mode base de données, obsolète en 7.3.0 et supprimé en 8.0.0. L'application l'appelle sur `127.0.0.1` et garde un WebSocket ouvert (`RTE_MODE=inbound`, voir [Modes](../rte/modes.html)) :

* Le conteneur `rte` ne reçoit plus `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET` ni `RTE_URL`, et prend les fichiers du job sur le volume partagé (`RTE_FILES=local`)
* Le seed de configuration du chart déclare un identifiant AnsibleForms avec le jeton et l'adresse, et le runner, `rte_mode: inbound`, qui s'authentifie avec. Avec le seed du chart, il n'y a rien à faire
* Avec `containers.rte.seedRunner: false`, ou un seed de configuration à vous (`CONFIG_SEED_PATH`), le runner ne s'ajoute plus lui-même. Déclarez-le vous-même, dans votre seed ou sous **Connexions → Runners** : un identifiant AnsibleForms avec `http://127.0.0.1:<port>` et le jeton, et un runner de type AnsibleForms avec `rte_mode: inbound` qui le nomme. Les notes que Helm affiche après la mise à niveau montrent comment faire

Depuis la 7.3.0, le chart installe aussi un runner à part, avec `runner.enabled` (voir [Un Runner sur Kubernetes](../installation/kubernetes.html#a-runner-on-kubernetes)).

---

## De la 7.8 à la 7.9

Le chart 7.9.0 exécute le [Runner](../rte/runner/) en Go à la place du runner Node, chaque job dans son propre pod (voir [Choisir l'image RTE](../installation/kubernetes.html#4-choose-the-rte-image)) :

* Fichiers du playbook sur le volume partagé : dans son dépôt ou dans `containers.rte.podPerJob.mounts`
* `containers.rte.podPerJob.enabled: false` garde le runner Node, chaque job dans son conteneur comme avant
* `keepOnUninstall` garde les volumes et les clés lors de `helm uninstall`, voir [Désinstallation](../installation/kubernetes.html#uninstalling)

### Playbooks qui utilisent des rôles ou des collections du volume

Sous Docker chaque job reçoit les rôles et collections du volume, dans `/etc/ansible/roles` et `/etc/ansible/collections`. Sous Kubernetes le pod d'un job ne monte que ce que liste [`containers.rte.podPerJob.mounts`](../installation/kubernetes.html#4-choose-the-rte-image) : un playbook qui s'en sert échoue.

Montez-les dans le pod de chaque job, en lecture seule, dans votre fichier de valeurs :

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /app/dist/persistent/ansible/roles          # dans le conteneur rte
          mountPath: /etc/ansible/roles                     # dans le pod de chaque job
        - path: /app/dist/persistent/ansible/collections
          mountPath: /etc/ansible/collections
```

Un chemin doit d'abord exister sur le volume, sinon Kubernetes crée un dossier vide de root : en `ansible.cfg`, il casse chaque job.

---

## 1. Trouver la nouvelle version du chart

Rafraîchissez le dépôt du chart et listez les versions disponibles :

```bash
helm repo update
helm search repo ansibleforms/ansibleforms --versions
```

---

## 2. Mettre à niveau la release

Lancez la même commande `helm upgrade` qu'à l'installation, avec votre fichier de valeurs et la nouvelle version du chart :

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version 7.0.0
```

Avec le registre OCI, utilisez `oci://ghcr.io/ansibleforms/charts/ansibleforms` comme chart.

---

## 3. Vérifier la mise à niveau

Attendez les nouveaux pods, puis lancez le test du chart, qui vérifie à la fois le serveur web et la connexion à la base de données :

```bash
kubectl -n ansibleforms get pods -w
helm test ansibleforms --namespace ansibleforms --logs
```

Dans AnsibleForms, **Aide → À propos** affiche la version en cours d'exécution, et **Paramètres → Statut** affiche l'état de santé de la base de données, du schéma et des autres systèmes dont AnsibleForms dépend.

---

## Revenir en arrière

Helm conserve l'historique de la release. Pour revenir à la révision précédente :

```bash
helm history ansibleforms --namespace ansibleforms
helm rollback ansibleforms --namespace ansibleforms
```

Si elle ne démarre pas sur la base de données mise à niveau, restaurez votre sauvegarde (voir le [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) du chart).
