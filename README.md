# DevSecOps Java Project

**Auteur :** AIT EL MAHJOUB Abdessamad – Master SDIA – ENSET Mohammedia  
**Module :** Sécurité des applications – Encadrant : M. Abdelmajid BOUSSELHAM  
**Année :** 2026–2027  
**Dépôt GitHub :** https://github.com/Abdessamad-PRO/lab1-devsecops

---

## 📋 Table des matières

- [Introduction](#introduction)
- [Objectifs](#objectifs)
- [Architecture du projet](#architecture-du-projet)
- [Configuration de l'environnement](#configuration-de-lenvironnement)
- [Application Spring Boot](#application-spring-boot)
- [Tests de sécurité](#tests-de-sécurité)
- [Pipeline DevSecOps](#pipeline-devsecops)
- [Résultats et analyses](#résultats-et-analyses)
- [Security Gates](#security-gates)
- [Synthèse](#synthèse)

---

## 🎯 Introduction

Ce projet est la réalisation de l'atelier pratique **« DevSecOps avec Java »** du module **Sécurité des applications**. L'objectif principal est d'intégrer la sécurité directement dans le cycle de développement d'une application Java Spring Boot grâce à un pipeline d'intégration continue (CI) exécuté par GitHub Actions.

La démarche suit la logique **« shift-left »** : les défauts de sécurité sont détectés le plus tôt possible (au moment du commit ou de la Pull Request) plutôt qu'en production. Chaque contrôle automatisé joue le rôle d'une **Security Gate** : si un contrôle échoue, la fusion dans la branche principale doit être bloquée.

---

## 🎓 Objectifs

1. **Développer** une application Spring Boot avec des endpoints REST sécurisés
2. **Implémenter** des tests de sécurité automatisés (Security Testing)
3. **Configurer** un pipeline CI/CD avec GitHub Actions
4. **Intégrer** des outils de sécurité :
   - **Trivy** : SCA (Software Composition Analysis) et Secret Scanning
   - **CodeQL** : SAST (Static Application Security Testing)
5. **Mettre en place** des Security Gates pour bloquer les régressions
6. **Détecter et corriger** des vulnérabilités réelles

---

## 🏗️ Architecture du projet

### Structure du projet

```
devsecops-java/
├── .github/
│   └── workflows/
│       ├── devsecops.yml      # Pipeline principal (CI + Trivy)
│       └── codeql.yml         # Analyse statique CodeQL
├── src/
│   ├── main/java/ma/enset/devsecops/
│   │   ├── DevsecopsApplication.java    # Application principale
│   │   ├── ApiController.java           # Endpoints REST
│   │   └── SecurityConfig.java         # Configuration sécurité
│   └── test/java/ma/enset/devsecops/
│       └── ApiSecurityTest.java        # Tests de sécurité
├── pom.xml                             # Configuration Maven
├── .gitignore
└── img/                                # Captures d'écran
```

### Technologies utilisées

| Élément | Version |
|---------|---------|
| Java | 21 |
| Spring Boot | 3.5.16 |
| Maven | 3.9+ |
| Spring Security | Inclus dans Spring Boot |
| JUnit | 5 |
| GitHub Actions | - |
| Trivy | v0.36.0 |
| CodeQL | v4 |

### Flux de travail DevSecOps

```
┌─────────────────┐
│ IntelliJ IDEA   │ ← Développement local
│ (Java 21, Maven)│
└────────┬────────┘
         │ git push
         ↓
┌─────────────────┐
│   GitHub Repo   │ ← Commit, branches, PRs
└────────┬────────┘
         │
         ↓
┌─────────────────────────────────────┐
│      GitHub Actions Pipeline       │
├─────────────────────────────────────┤
│ 1. CI Tests (JUnit/MockMvc)         │ ← Security Testing
│ 2. Trivy Scan (SCA + Secrets)      │ ← Vulnerability Detection
│ 3. CodeQL Analysis (SAST)          │ ← Static Analysis
│ 4. Security Gates (Ruleset)        │ ← Blocking Logic
└─────────────────────────────────────┘
         │
         ↓
   [SUCCESS] → Fusion autorisée
   [FAILURE] → Fusion bloquée
```

---

## ⚙️ Configuration de l'environnement

### Prérequis

- Java 21
- Maven 3.9+
- Git
- Compte GitHub
- IntelliJ IDEA (recommandé)

### Commandes de vérification

```bash
java -version
mvn -version
git --version
```

### Compilation et exécution locale

```bash
# Compiler le projet
mvn clean compile

# Démarrer l'application
mvn spring-boot:run

# Exécuter les tests
mvn test

# Build complet avec tests
mvn clean verify
```

---

## 🚀 Application Spring Boot

### Endpoints REST

L'application expose deux endpoints REST :

| Endpoint | Accès | Description |
|----------|-------|-------------|
| `GET /api/public` | Public | Renvoie `{"message":"Bienvenue"}` |
| `GET /api/admin/report` | ADMIN uniquement | Renvoie `{"report":"ADMIN_ONLY"}` |

### Politique de sécurité attendue

| Endpoint | Anonyme | USER | ADMIN |
|----------|---------|------|-------|
| `/api/public` | 200 | 200 | 200 |
| `/api/admin/report` | 401 | 403 | 200 |

**Codes HTTP :**
- **200** : Succès
- **401 Unauthorized** : Non authentifié (aucune identité fournie)
- **403 Forbidden** : Authentifié mais non autorisé (rôle insuffisant)

### Code source : ApiController.java

```java
@RestController
public class ApiController {
    @GetMapping("/api/public")
    public Map<String, String> welcome() {
        return Map.of("message", "Bienvenue");
    }

    @GetMapping("/api/admin/report")
    public Map<String, String> report() {
        return Map.of("report", "ADMIN_ONLY");
    }
}
```

### Configuration de sécurité : SecurityConfig.java

```java
@Configuration
public class SecurityConfig {
    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http)
            throws Exception {
        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().denyAll()
            )
            .httpBasic(Customizer.withDefaults())
            .build();
    }
}
```

**Règle clé :** `.hasRole("ADMIN")` assure que seul le rôle ADMIN peut accéder aux endpoints d'administration.

---

## 🔒 Tests de sécurité

### Tests JUnit avec MockMvc

La classe `ApiSecurityTest` utilise MockMvc pour simuler des requêtes HTTP sans démarrer réellement le serveur, et `@WithMockUser` pour simuler des utilisateurs authentifiés avec des rôles spécifiques.

```java
@SpringBootTest
@AutoConfigureMockMvc
class ApiSecurityTest {
    @Autowired MockMvc mvc;

    @Test
    void publicEndpointIsAccessible() throws Exception {
        mvc.perform(get("/api/public"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.message").value("Bienvenue"));
    }

    @Test
    void anonymousCannotAccessAdmin() throws Exception {
        mvc.perform(get("/api/admin/report"))
            .andExpect(status().isUnauthorized());
    }

    @Test
    @WithMockUser(roles = "USER")
    void userCannotAccessAdmin() throws Exception {
        mvc.perform(get("/api/admin/report"))
            .andExpect(status().isForbidden());
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void adminCanAccessReport() throws Exception {
        mvc.perform(get("/api/admin/report"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.report").value("ADMIN_ONLY"));
    }
}
```

### Résultats des tests

| Test | Identité | HTTP attendu | Description |
|------|----------|--------------|-------------|
| `publicEndpointIsAccessible` | Anonyme | 200 | Endpoint public accessible |
| `anonymousCannotAccessAdmin` | Anonyme | 401 | Admin refusé si non authentifié |
| `userCannotAccessAdmin` | USER | 403 | Admin refusé si rôle USER |
| `adminCanAccessReport` | ADMIN | 200 | Admin accessible si rôle ADMIN |

### Défaut initial détecté

**Avant correction :** La règle `.authenticated()` était utilisée au lieu de `.hasRole("ADMIN")`, ce qui permettait à tout utilisateur authentifié (y compris USER) d'accéder aux endpoints d'administration.

**Erreur :** `Status expected:<403> but was:<200>`

**Correction :** Remplacer `.authenticated()` par `.hasRole("ADMIN")` pour appliquer le principe du moindre privilège.

---

## 🔄 Pipeline DevSecOps

### Workflow GitHub Actions : devsecops.yml

```yaml
name: DevSecOps
on:
  push:
  pull_request:
permissions:
  contents: read
jobs:
  ci-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: '21'
          cache: maven
      - name: Build and security tests
        run: mvn -B clean verify
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Trivy filesystem scan
        uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25
        with:
          scan-type: fs
          scan-ref: '.'
          scanners: 'vuln,secret'
          format: table
          severity: 'HIGH,CRITICAL'
          exit-code: '1'
```

### Workflow CodeQL : codeql.yml

```yaml
name: CodeQL
on:
  push:
  pull_request:
permissions:
  contents: read
  security-events: write
jobs:
  analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Initialize CodeQL
        uses: github/codeql-action/init@v4
        with:
          languages: java-kotlin
          build-mode: none
          queries: security-extended
      - name: Analyze Java code
        uses: github/codeql-action/analyze@v4
```

### Composants du pipeline

| Composant | Outil | Rôle |
|-----------|-------|------|
| CI Tests | JUnit / MockMvc | Vérification des règles d'accès |
| SCA | Trivy | Détection de vulnérabilités dans les dépendances |
| Secret Scanning | Trivy | Recherche de secrets exposés |
| SAST | CodeQL | Analyse statique du code source Java |
| Security Gates | Ruleset GitHub | Bloque la fusion si un check échoue |

---

## 📊 Résultats et analyses

### 1. Premier exécution du pipeline (avant correction)

![Actions Test Failed](img/actions_test_failed.png)

**Résultat :** Le job `ci-tests` échoue à cause du test `userCannotAccessAdmin` (attendu 403, obtenu 200). Le pipeline reproduit exactement le comportement observé en local.

### 2. Test de l'endpoint public

![API Public](img/apoi_public_simple_debut.png)

**Résultat :** L'endpoint public `/api/public` renvoie HTTP 200 avec le message JSON `{"message":"Bienvenue"}`.

### 3. Correction du contrôle d'accès

Après avoir remplacé `.authenticated()` par `.hasRole("ADMIN")` dans `SecurityConfig.java` :

- **Tests JUnit :** 4/4 réussis
- **Pipeline CI :** Succès
- **Vérification fonctionnelle :** Conforme à la politique attendue

### 4. Détection de dépendance vulnérable (SCA)

Introduction volontaire de `commons-text:1.9` (vulnérable CVE-2022-42889) :

**Fiche de vulnérabilité :**

| Élément | Valeur |
|---------|--------|
| Bibliothèque | Apache Commons Text |
| Version vulnérable | 1.9 |
| Identifiant CVE | CVE-2022-42889 (Text4Shell) |
| Gravité | CRITICAL (CVSS v3 : 9.8) |
| Version corrigée | 1.10.0 ou supérieure |
| Catégorie OWASP | A06:2021 – Vulnerable and Outdated Components |

**Description :** Les interpréteurs de chaînes de Commons Text 1.5 à 1.9 acceptent des préfixes dangereux (`script:`, `dns:`, `url:`). Si une application passe des données non fiables à `StringSubstitutor`, un attaquant peut provoquer une **exécution de code à distance (RCE)**.

**Résultat Trivy :** Le job `security-scan` échoue, détectant la dépendance vulnérable.

### 5. Correction de la dépendance

Après mise à jour de Commons Text vers une version corrigée :

- **Job Trivy :** Succès
- **Alerte CVE :** Disparue
- **Tests JUnit :** 4/4 réussis (inchangés)

### 6. Analyse CodeQL (SAST)

![CodeQL Success](img/codeql_bon.png)

**Résultat :** L'analyse CodeQL s'exécute avec succès et ne remonte aucune alerte pour cette application de laboratoire.

![CodeQL Status](img/suucess_status_codeql.png)

**Statut :** Le workflow CodeQL se termine en succès après environ 1 min 20 s.

![CodeQL No Alerts](img/codeql_alertes_rien.png)

**Onglet Security :** Aucune alerte ouverte (0 Open / 0 Closed).

**Note importante :** Un workflow réussi ne signifie pas que l'application est exempte de vulnérabilités. CodeQL n'a pas signalé le défaut `.authenticated()` car cette erreur de **logique métier** est détectée par les tests de sécurité, pas par l'analyse statique. Les outils sont **complémentaires**.

### 7. Secret Scanning

**Configuration Trivy :** `scanners: 'vuln,secret'`

**Résultat :** Aucun secret de gravité HIGH/CRITICAL détecté dans le dépôt.

**Mesures en place :**
- `.gitignore` exclut les fichiers sensibles (répertoire `target/`, fichiers IDE, fichiers d'environnement)
- Aucun secret réel utilisé pour les tests
- Procédure de réponse documentée en cas de fuite

---

## 🚦 Security Gates

### Configuration du Ruleset GitHub

![Ruleset Creation](img/creation_ruleset.png)

Un **Ruleset** nommé **« Protect main branch »** a été créé dans *Settings → Rules → Rulesets*.

**Règles configurées :**
- **Require a pull request before merging** : Plus de push direct sur la branche principale
- **Require status checks to pass before merging** : Checks obligatoires
  - `ci-tests`
  - `security-scan`
  - `analyze` (CodeQL)
- **Aucun contournement par les administrateurs** (pas de « bypass »)

### Vérification des checks

![Checks Verified](img/test_check_verifies.png)

Sur la Pull Request #1, tous les checks se terminent avec succès :
- **Message :** « All checks have passed – 7 successful checks »
- **Fusion :** Autorisée

### Test de régression (Partie 10)

Réintroduction volontaire du défaut `.authenticated()` pour vérifier le blocage :

![Test Failed](img/test_failed_after_authorised_partie10.png)

**Résultat local :** 1 test échoue sur 4 (`userCannotAccessAdmin` : Status expected:<403> but was:<200>).

![Pull Request Failed](img/pull_failed_ci_test_after_authirized_partie10.png)

**Résultat pipeline :** La Pull Request #2 affiche « Some checks were not successful : 2 failing, 5 successful checks ».

**Tableau des checks sur la régression :**

| Check | Résultat |
|-------|----------|
| DevSecOps / ci-tests (pull_request) | **Échec** après 15 s |
| DevSecOps / ci-tests (push) | **Échec** après 31 s |
| CodeQL (analyze + code scanning results) | Succès |
| DevSecOps / security-scan (pull_request,.push) | Succès |

**Conclusion :** Le job `ci-tests` échoue à cause du test `userCannotAccessAdmin`. Comme `ci-tests` est un check obligatoire de la Security Gate, la Pull Request ne remplit pas les conditions de fusion. La régression de sécurité est **bloquée** avant d'atteindre la branche principale.

**Enseignement :** Seul le **Security Testing** (JUnit/MockMvc) détecte cette régression : Trivy (SCA/secrets) et CodeQL (SAST) restent au vert car le code est syntaxiquement valide et n'utilise aucune bibliothèque vulnérable. Les tests de sécurité automatisés sont donc indispensables pour protéger la **logique d'autorisation**.

### Fusion finale de la Pull Request #1

![Merged PR](img/admin_fix_merged.png)

**Résultat :** La Pull Request #1 est fusionnée avec succès :
- 4 commits fusionnés dans `Main`
- 7 checks passés
- 2 fichiers modifiés (+21 −1)

---

## 📈 Synthèse

### Tableau de synthèse des contrôles

| Contrôle | Outil | Problème détecté | Résultat final |
|----------|-------|------------------|----------------|
| **Security Testing** | JUnit / MockMvc | Contrôle d'accès défaillant : `/api/admin/**` en `.authenticated()` (USER obtient 200 au lieu de 403) – OWASP A01 | Corrigé avec `.hasRole("ADMIN")` : 4/4 tests réussis |
| **SCA** | Trivy | Dépendance vulnérable commons-text 1.9 (CVE-2022-42889, CRITICAL) – OWASP A06 | Dépendance mise à jour ; job `security-scan` réussi |
| **Secret Scanning** | Trivy (`secret`) | Aucun secret détecté ; `.gitignore` en place | Dépôt sain ; procédure de réponse documentée |
| **SAST** | CodeQL (`security-extended`) | Aucune alerte sur l'application de laboratoire | Analyse exécutée avec succès (0 alerte) |
| **Security Gates** | Ruleset GitHub (PR + status checks) | Régression `.authenticated()` réintroduite (PR #2) : `ci-tests` en échec | Régression bloquée ; PR #1 conforme fusionnée |

### Vérifications finales

| Vérification | Statut |
|--------------|--------|
| Projet importé dans IntelliJ IDEA | ✔ |
| Application Spring Boot exécutée | ✔ |
| Défaut de contrôle d'accès détecté | ✔ |
| Tests JUnit exécutés avant correction | ✔ |
| Pipeline GitHub Actions opérationnel | ✔ |
| Contrôle d'accès corrigé | ✔ |
| Tests JUnit réussis après correction | ✔ |
| Dépendance vulnérable détectée par Trivy | ✔ |
| Dépendance vulnérable corrigée | ✔ |
| Résultats du Secret Scanning examinés | ✔ |
| Analyse CodeQL exécutée | ✔ |
| Security Gates configurées | ✔ |
| Blocage d'une régression vérifié | ✔ |
| Pull Request finale examinée | ✔ |

---

## 🎓 Conclusion

Cet atelier a permis de construire un pipeline DevSecOps complet autour d'une application Spring Boot :

1. **Détection et correction d'un défaut de contrôle d'accès** (OWASP A01) par les tests de sécurité automatisés
2. **Identification et résolution d'une dépendance vulnérable** (Commons Text, CVE-2022-42889) par Trivy
3. **Mise en place d'une analyse statique** avec CodeQL
4. **Configuration de Security Gates** via un ruleset GitHub imposant Pull Request et checks obligatoires

Le test de régression démontre l'intérêt concret des **Security Gates** : la réintroduction du défaut est stoppée par la CI avant d'atteindre la branche principale. Il montre aussi que les outils sont **complémentaires** :
- Les tests protègent la logique d'autorisation
- La SCA protège les composants tiers
- Le SAST protège les défauts de code
- Le Secret Scanning protège les informations sensibles

Un pipeline vert n'est pas une preuve d'absence de vulnérabilité, mais l'ensemble de ces contrôles crée une défense en profondeur efficace.

---

## 🚀 Pistes d'amélioration

- Vérifier que la cible du ruleset correspond exactement à la branche `Main` et ajouter la règle « Require code scanning results »
- Activer Dependabot (alertes et mises à jour automatiques) et la Push Protection de GitHub
- Ajouter des tests de sécurité supplémentaires (autres rôles, méthodes HTTP, CSRF, en-têtes de sécurité)
- Compléter par un test dynamique (DAST) sur l'application déployée
- Intégrer des outils de conteneur de sécurité (ex: scanning d'images Docker)
- Ajouter des tests de performance et de charge

---

## 📚 Références

- **Dépôt GitHub :** https://github.com/Abdessamad-PRO/lab1-devsecops

---

## 📝 Auteur

**AIT EL MAHJOUB Abdessamad**  
Master SDIA – ENSET Mohammedia  
Université Hassan II de Casablanca  
Année universitaire 2026–2027
