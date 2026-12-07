# Rendu – Atelier Kubernetes 2026

**Étudiant :** Hassan Paziaud – EFREI Paris, I3-RS

---

### 1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?

3 nœuds :
- `k3d-lab-server-0` : rôle **control-plane** (le master, qui gère le cluster : API server, scheduler, etc.)
- `k3d-lab-agent-0` et `k3d-lab-agent-1` : **workers** (rôle `<none>`), ils font tourner les pods.

### 2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?

`docker ps` montre 4 conteneurs : `k3d-lab-server-0`, `k3d-lab-agent-0`, `k3d-lab-agent-1` (image `rancher/k3s`) et `k3d-lab-serverlb` (proxy load balancer qui publie le port 8081 et l'API sur 37027).
Concrètement, un nœud k3d est un **conteneur Docker qui fait tourner k3s** (une distribution Kubernetes légère).

### 3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ?

Un **Deployment** `web`, qui a créé un **ReplicaSet** `web-68d995574f`, qui a créé un **Pod** `web-68d995574f-xxxxx`.
La commande `kubectl expose` a ensuite ajouté le **Service** `web` (ClusterIP 10.43.80.14, port 80).

### 4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?

Un nouveau pod (`web-68d995574f-bplj8`) a été recréé automatiquement. Le ReplicaSet maintient l'**état désiré** (1 réplica) : dès qu'un pod disparaît, il en recrée un.

### 5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?

Non. La modification avait été faite avec `kubectl exec` dans le système de fichiers du conteneur, qui est **éphémère**. Le nouveau pod repart de l'image nginx d'origine : la page « Welcome to nginx! » est revenue.

### 6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?

`kubectl port-forward svc/web` résout le Service vers **un pod précis** au lancement et reste attaché à lui. Ce pod ayant été supprimé, le tunnel s'est coupé (`Exit 1`). Il faut relancer le port-forward vers le nouveau pod.

### 7. Quelle différence entre `kubectl create` et `kubectl apply` ?

- `kubectl create` est **impératif** : il crée l'objet et échoue s'il existe déjà.
- `kubectl apply` est **déclaratif** : il crée ou met à jour l'objet pour qu'il corresponde au fichier YAML. On peut le relancer autant de fois qu'on veut, et le fichier (versionné dans Git) devient la référence.

### 8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?

Le `selector` (ici `app: site`) indique, par les labels, **vers quels pods le Service envoie le trafic**.
S'il ne correspond à aucun pod, le Service n'a **aucun endpoint** : les requêtes échouent (connexion refusée ou timeout).

### 9. Sur quels nœuds se trouvent vos 3 réplicas ?

```
NAME READY STATUS RESTARTS AGE IP NODE NOMINATED NODE READINESS GATES
site-6f584f8c4c-qp4tv 1/1 Running 0 2m50s 10.42.2.7 k3d-lab-server-0 <none> <none>
site-6f584f8c4c-xsrs8 1/1 Running 0 2m38s 10.42.1.8 k3d-lab-agent-1 <none> <none>
site-6f584f8c4c-xvg5p 1/1 Running 0 2m38s 10.42.0.5 k3d-lab-agent-0 <none> <none>
```

Les 3 réplicas sont répartis sur les 3 nœuds (un par nœud).

### 10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?

Le pod était en **`ErrImagePull`** puis **`ImagePullBackOff`**.
La cause est donnée par **`kubectl describe pod site-5b4f7758d-wbdkb`**, dans la section Events :
`failed to resolve reference "docker.io/library/nginx:9.99": not found`. Cette image n'existe pas.

### 11. Pendant la panne, le site restait-il accessible ? Pourquoi ?

Oui (`curl` affichait toujours « Bienvenue sur mon site »). Pendant un **rolling update**, Kubernetes ne supprime les anciens pods qu'une fois les nouveaux prêts. Le nouveau pod n'a jamais démarré, donc les 3 anciens pods (`nginx:1.27`) ont continué à servir le trafic. On est ensuite revenu en arrière avec `kubectl rollout undo deploy/site`.

### 12. URL publique de votre Mario :

https://super-duper-eureka-jvrjgqrqxxghj797-8585.app.github.dev/

### 13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?

```
$ kubectl get deploy,svc mario
NAME READY UP-TO-DATE AVAILABLE AGE
deployment.apps/mario 1/1 1 1 18s
NAME TYPE CLUSTER-IP EXTERNAL-IP PORT(S) AGE
service/mario ClusterIP 10.43.147.152 <none> 85/TCP 18s
```

Oui : Portainer et `kubectl` parlent au même composant, l'**API server de Kubernetes (kube-apiserver)**. Ce sont deux clients de la même API : un objet créé dans Portainer est donc immédiatement visible avec `kubectl`, et inversement.

---
## Bonus réalisés

- **A** : Ingress `site` (Traefik) qui répond sur le port 8081 (`k8s/bonus/ingress.yaml`)
- **B** : readinessProbe HTTP + requests/limits CPU et mémoire sur le Deployment `site`
- **C** : `kubectl drain` / `uncordon` de `k3d-lab-agent-0` : les pods ont été replanifiés sur les autres nœuds
- **D** : namespace `dev` avec un Deployment `web-dev` isolé

## Score de ./scripts/check.sh
```
  ✔ Le Deployment 'site' est disponible
  ✔ 'site' utilise la ConfigMap 'site-html'
  ✔ Le Service 'site' a des endpoints

Exercice 5 — Scaling & mises à jour
  ✔ 'site' a au moins 3 réplicas prêts
  ✔ Les pods 'site' sont répartis sur ≥ 2 nœuds
  ✔ L'image de 'site' est versionnée (nginx:x.y)
  ✔ Au moins une mise à jour a été déployée

Exercice 6 — Portainer & Mario
  ✔ Portainer est disponible
  ✔ Le Deployment 'mario' est disponible

Bonus
  ✔ A — L'Ingress 'site' répond sur le port 8081
  ✔ B — 'site' a une readinessProbe
  ✔ B — 'site' a des limites de ressources

Score : 18 / 18  (l'exercice 3 n'est pas vérifiable automatiquement)
```
