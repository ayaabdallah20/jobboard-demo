# Corrections de sécurité — JobBoard DevSecOps (Commit 2)

Ce commit corrige les **6 vulnérabilités OWASP** démontrées dans le commit précédent.
Les fichiers ci-dessous remplacent leur version vulnérable.

| # | Vulnérabilité (OWASP) | Fichier(s) corrigé(s) | Correctif appliqué |
|---|---|---|---|
| **V1** | Injection SQL (A03) | `backend/app/routers/jobs.py` | Requête paramétrée via l'ORM (plus de SQL concaténé) ; la requête SQL n'est plus exposée dans la réponse |
| **V2** | IDOR (A01) | `backend/app/routers/cvs.py` | Contrôle de propriété : un utilisateur n'accède/ne télécharge que ses propres CV (sinon 403) |
| **V3** | XSS stocké (A03) | `backend/app/sanitize.py`, `backend/app/routers/jobs.py`, `frontend/src/lib/sanitize.js`, `JobDetail.jsx`, `Candidate.jsx`, `Recruiter.jsx` | Assainissement du HTML avec `bleach` (serveur) + sanitize côté client |
| **V4** | Upload non sécurisé (A08) | `backend/app/routers/cvs.py` | Validation extension/type/taille (PDF uniquement) + nom de fichier aléatoire |
| **V5** | Authentification faible (A07) | `backend/app/security.py`, `backend/app/routers/auth.py` | Hachage **bcrypt** (au lieu de MD5) ; plus de mot de passe loggé ; rôles vérifiés côté serveur |
| **V6** | Mauvaise configuration (A05) | `backend/app/config.py`, `backend/app/main.py` | Secret JWT via variable d'environnement (plus de valeur en dur) ; `DEBUG=false` par défaut ; endpoint `/api/debug/config` supprimé ; en-têtes de sécurité ajoutés |

## Dépendances mises à jour (`backend/requirements.txt`)
- `pyjwt>=2.14.0` (corrige les CVE critiques de contournement d'authentification)
- `python-multipart>=0.0.30` (corrige path traversal + DoS)
- `bcrypt>=4.2` (hachage des mots de passe)
- `bleach>=6.2` (assainissement anti-XSS)

## Effet sur le pipeline
- **Semgrep (SAST)** : plus de MD5, plus de mot de passe loggé → 0 finding bloquant
- **Trivy (dépendances)** : 0 CVE
- → Pipeline **VERT** 🟢

## Vérification manuelle (mêmes tests qu'avant)
- SQLi : la recherche renvoie un résultat normal, plus d'exfiltration
- IDOR : accès au CV d'un autre → **403 Forbidden**
- Misconfig : `/api/debug/config` → **404 Not Found**
- XSS : le script injecté est neutralisé (aucun pop-up)
