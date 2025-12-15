# 🎯 SUITE DE LA CONFIGURATION

## 📝 1. MODIFICATIONS BaseTest.java

### **Ajouter cette variable (après ligne 22)**

```java
protected PageObjectManager pom;
protected String clientCertificate = null;  // ✅ AJOUTER cette ligne
```

---

### **Modifier la signature @BeforeMethod (ligne 24)**

**AVANT :**
```java
@BeforeMethod(alwaysRun = true)
public void setUp() {
```

**APRÈS :**
```java
@BeforeMethod(alwaysRun = true)
@Parameters({"certificate"})  // ✅ AJOUTER cette ligne
public void setUp(@Optional String certificate, Method method) {  // ✅ MODIFIER cette ligne
```

---

### **Ajouter ce bloc JUSTE APRÈS "System.out.println(@BeforeMethod START...)"**

```java
System.out.println("\n========================================");
System.out.println("==> @BeforeMethod START: " + method.getName());
// ✅ AJOUTER CES LIGNES ICI ↓
if (certificate != null && !certificate.isEmpty()) {
    this.clientCertificate = certificate;
    System.out.println("==> Certificat demandé: " + certificate);
    System.setProperty("test.client.certificate", certificate);
} else {
    System.out.println("==> Aucun certificat spécifié (DEFAULT)");
    System.setProperty("test.client.certificate", "DEFAULT");
}
// ✅ FIN DES LIGNES À AJOUTER ↑
System.out.println("========================================");
```

---

### **Modifier la ligne logger.info (ligne ~35)**

**AVANT :**
```java
logger.info("WebDriver initialisé avec succès");
```

**APRÈS :**
```java
logger.info("WebDriver initialisé avec certificat: " + 
    (clientCertificate != null ? clientCertificate : "DEFAULT"));
```

---

### **Modifier le bloc finally dans tearDown() (ligne ~50)**

**AVANT :**
```java
} finally {
    driver = null;
    testContext = null;
    pom = null;
    reportManager = null;
}
```

**APRÈS :**
```java
} finally {
    System.clearProperty("test.client.certificate");  // ✅ AJOUTER
    driver = null;
    testContext = null;
    pom = null;
    reportManager = null;
    clientCertificate = null;  // ✅ AJOUTER
}
```

---

### **Ajouter cet import en haut du fichier**

```java
import org.testng.annotations.Parameters;
import org.testng.annotations.Optional;  // ✅ AJOUTER
import java.lang.reflect.Method;  // ✅ AJOUTER si pas déjà présent
```

---

## 📁 2. CRÉATION DES PROFILS FIREFOX

### **✅ MÉTHODE SIMPLE : Copier-Coller-Renommer**

```bash
# Depuis la racine du projet
cd /path/to/your/project

# Créer le dossier principal
mkdir firefox-profiles

# Copier votre profil existant 3 fois
cp -r profile firefox-profiles/profile-expcorstet
cp -r profile firefox-profiles/profile-pilban
cp -r profile firefox-profiles/profile-default
```

**Vérifier la structure :**
```bash
tree -L 2 firefox-profiles

firefox-profiles/
├── profile-expcorstet/
│   ├── cert9.db
│   ├── key4.db
│   ├── prefs.js
│   └── ... (autres fichiers)
├── profile-pilban/
│   ├── cert9.db
│   ├── key4.db
│   ├── prefs.js
│   └── ...
└── profile-default/
    ├── cert9.db
    ├── key4.db
    ├── prefs.js
    └── ...
```

---

### **Configuration manuelle de chaque profil :**

#### **1️⃣ Configurer profile-expcorstet**

```bash
firefox -profile $(pwd)/firefox-profiles/profile-expcorstet -no-remote
```

**Dans Firefox :**
1. Aller sur : `https://vsbr1-scpxvpxy01.qatest.rec.sabr.znp.stet`
2. Popup certificat apparaît
3. ✅ **Sélectionner : EXPCORSTET [06:A1]**
4. ✅ **COCHER "Remember this decision"**
5. Cliquer OK
6. Vérifier que la page se charge
7. **Fermer Firefox complètement**

---

#### **2️⃣ Configurer profile-pilban**

```bash
firefox -profile $(pwd)/firefox-profiles/profile-pilban -no-remote
```

**Dans Firefox :**
1. Aller sur : `https://vsbr1-scpxvpxy01.qatest.rec.sabr.znp.stet`
2. Popup certificat apparaît
3. ✅ **Sélectionner : PILBAN_FR [06:82]**
4. ✅ **COCHER "Remember this decision"**
5. Cliquer OK
6. Vérifier que la page se charge
7. **Fermer Firefox complètement**

---

#### **3️⃣ Configurer profile-default (optionnel)**

```bash
firefox -profile $(pwd)/firefox-profiles/profile-default -no-remote
```

**Dans Firefox :**
1. Configuration générique (laisser tel quel)
2. Fermer Firefox

---

### **Vérification que les certificats sont enregistrés :**

```bash
# Vérifier que cert9.db existe et n'est pas vide
ls -lh firefox-profiles/profile-expcorstet/cert9.db
ls -lh firefox-profiles/profile-pilban/cert9.db

# Les fichiers doivent avoir une taille > 0 bytes
# Exemple de sortie attendue:
# -rw-r--r-- 1 user user 288K Dec 13 10:30 cert9.db
```

---

## 📝 3. CE QUI RESTE À FAIRE

### **✅ Configuration testng.xml**

**Créer/Modifier `testng.xml` à la racine du projet :**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
<suite name="Suite1" verbose="1">
    
    <listeners>
        <listener class-name="com.robotCore.listeners.EventReporter"/>
    </listeners>
    
    <!-- Tests avec EXPCORSTET -->
    <test name="Tests_EXPCORSTET">
        <parameter name="certificate" value="EXPCORSTET"/>
        <classes>
            <class name="com.samanger.tests.SABRIHM_244_Test"/>
        </classes>
    </test>
    
    <!-- Tests avec PILBAN_FR -->
    <test name="Tests_PILBAN_FR">
        <parameter name="certificate" value="PILBAN_FR"/>
        <classes>
            <class name="com.samanger.tests.SABRIHM_241"/>
        </classes>
    </test>
    
</suite>
```

---

## 🔧 PROCÉDURE COMPLÈTE (RÉCAPITULATIF)

```bash
# ============================================
# ÉTAPE 1: Créer les profils (copier-coller)
# ============================================
cd /path/to/your/project
mkdir firefox-profiles
cp -r profile firefox-profiles/profile-expcorstet
cp -r profile firefox-profiles/profile-pilban
cp -r profile firefox-profiles/profile-default

# ============================================
# ÉTAPE 2: Configurer profile-expcorstet
# ============================================
firefox -profile $(pwd)/firefox-profiles/profile-expcorstet -no-remote
# → Sélectionner EXPCORSTET [06:A1]
# → Cocher "Remember this decision"
# → Fermer Firefox

# ============================================
# ÉTAPE 3: Configurer profile-pilban
# ============================================
firefox -profile $(pwd)/firefox-profiles/profile-pilban -no-remote
# → Sélectionner PILBAN_FR [06:82]
# → Cocher "Remember this decision"
# → Fermer Firefox

# ============================================
# ÉTAPE 4: Vérifier les profils
# ============================================
ls -lh firefox-profiles/*/cert9.db
# Tous les fichiers doivent exister et avoir une taille > 0

# ============================================
# ÉTAPE 5: Tester
# ============================================
mvn clean test -DsuiteXmlFile=testng.xml
```

---

## ✅ CHECKLIST FINALE

```
BaseTest.java:
[ ] Variable clientCertificate ajoutée
[ ] @Parameters({"certificate"}) ajouté sur @BeforeMethod
[ ] Signature setUp() modifiée avec @Optional String certificate
[ ] Bloc de configuration certificat ajouté dans setUp()
[ ] logger.info modifié pour afficher certificat
[ ] System.clearProperty() ajouté dans finally
[ ] clientCertificate = null ajouté dans finally
[ ] Import Optional et Method ajoutés

Firefox Profiles:
[ ] Dossier firefox-profiles/ créé
[ ] profile-expcorstet copié et configuré avec EXPCORSTET
[ ] profile-pilban copié et configuré avec PILBAN_FR
[ ] profile-default copié (optionnel)
[ ] cert9.db existe dans chaque profil (taille > 0)

Configuration:
[ ] testng.xml créé avec paramètres certificate
[ ] DriverManager.java déjà mis à jour ✅

Test:
[ ] mvn clean test -DsuiteXmlFile=testng.xml
```

---

## 🚨 SI PROBLÈME LORS DE LA COPIE

**Si le dossier "profile" contient un fichier de lock :**

```bash
# Supprimer les fichiers de lock avant copie
rm -f profile/.parentlock
rm -f profile/lock

# Puis copier
cp -r profile firefox-profiles/profile-expcorstet
cp -r profile firefox-profiles/profile-pilban
```

---

**Résumé : Tu peux simplement faire copier-coller 3 fois ton dossier `profile` existant et le renommer. Puis configurer manuellement chaque profil avec Firefox en ligne de commande.** 🎯

**Une fois les profils créés et BaseTest modifié, lance un test pour vérifier !**
