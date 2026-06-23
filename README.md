<<<<<<< HEAD
# Pipeline GWAS blé PED/MAP → PLINK → GAPIT

Ce dépôt contient un pipeline reproductible pour conduire une analyse GWAS de bout en bout à partir de fichiers **PED/MAP** de blé (un exemple de modèle d'étude parmi tent d'autre).

Les fichiers fournis ici ont été préparés pour tes données :
- `geno420K_SNP_OTV_2023_wp2_ext_BS-Wheat selected(1).ped`
- `geno420K_SNP_OTV_2023_wp2_ext_BS-Wheat selected(1).map`

Dans le fichier `.map`, les SNP sont au format PLINK classique `CHR SNP genetic_distance BP`, par exemple les premières lignes contiennent des marqueurs `AX-*` avec chromosome et position. Le fichier `.map` chargé contient **715 SNP** et le `.ped` contient **282 lignées/individus**.

> Important : le fichier `phenotype_simulated.txt` fourni est **simulé**. Il sert à tester le pipeline jusqu'au bout. Pour une vraie GWAS, remplace `Trait_simulated` par vos mesures phénotypiques.

---

## 1. Structure du projet

```text
GWAS_ble_pipeline_GitHub/
├── data/
│   └── phenotype_simulated.txt
├── docs/
│   └── sample_ids_from_ped.tsv
├── scripts/
│   ├── config.sh
│   ├── config.R
│   ├── 00_prepare_project.sh
│   ├── 01_qc_plink.sh
│   ├── 02_pca_and_recode_plink.sh
│   ├── 03_qc_pca_plots.R
│   ├── 04_prepare_gapit_inputs.R
│   ├── 05_run_gapit_models.R
│   └── 06_collect_significant_snps.R
├── qc/
├── results/
└── figures/
```

---

## 2. Prérequis

### Logiciels

- Linux, macOS ou WSL Ubuntu sous Windows
- [PLINK 1.9](https://www.cog-genomics.org/plink/)
- R ≥ 4.2
- Packages R : `data.table`, `devtools`, `GAPIT`

Installation R minimale :

```r
install.packages(c("data.table", "devtools"))
devtools::install_github("jiabowang/GAPIT")
```

---

## 3. Installation rapide

Décompresse le projet :

```bash
unzip GWAS_ble_pipeline_GitHub.zip
cd GWAS_ble_pipeline_GitHub
```

Copie tes fichiers PED/MAP dans le dossier `data/` avec les noms attendus (vous pouvez modifier les noms a votre convenance) :

```bash
bash scripts/00_prepare_project.sh "/chemin/vers/ton_fichier.ped" "/chemin/vers/ton_fichier.map"
```

Cela crée :

```text
data/ble.ped
data/ble.map
```

---

## 4. Fichier phénotype

Le fichier fourni est :

```text
data/phenotype_simulated.txt
```

Colonnes :

```text
FID   IID   Taxa   Trait_simulated   Trait2_simulated
```

Pour une vraie GWAS, garde au minimum :

```text
FID   IID   Taxa   Ton_Trait
```

Dans ce pipeline, `Taxa = FID`, car la première colonne du `.ped` correspond aux noms de lignées.

Exemple :

```text
FID       IID                         Taxa      Hauteur
ACCOR     16_PBW180_H02_5092013.CEL   ACCOR     92.4
ACCROC    24_PBW181_H03_5092013.CEL   ACCROC    88.1
```

Ensuite, modifie `scripts/config.R` :

```r
trait_name <- "Hauteur"
```

Et `scripts/config.sh` :

```bash
TRAIT_NAME="Hauteur"
```

---

## 5. Lancer le pipeline complet

```bash
bash scripts/01_qc_plink.sh
bash scripts/02_pca_and_recode_plink.sh
Rscript scripts/03_qc_pca_plots.R
Rscript scripts/04_prepare_gapit_inputs.R
Rscript scripts/05_run_gapit_models.R
Rscript scripts/06_collect_significant_snps.R
```

---

## 6. Étapes réalisées

### A. Conversion PLINK

```bash
plink --file data/ble --allow-extra-chr --make-bed --out qc/ble_raw
```

### B. Contrôle qualité

Le pipeline applique :

```bash
--mind 0.10
--geno 0.10
--maf 0.05
```

Vous pouvez ajuster ces seuils dans `scripts/config.sh`.

Pour un petit panel, tu peux tester :

```bash
MAF=0.03
```

ou :

```bash
MAF=0.01
```

### C. HWE

Le pipeline génère uniquement un rapport HWE :

```bash
plink --hardy
```

Chez le blé, surtout avec lignées, autogamie, sélection et structure de population, il ne faut pas filtrer automatiquement les SNP sur HWE sans justification biologique.

### D. PCA

Le pipeline réalise un LD pruning puis une PCA :

```bash
--indep-pairwise 50 5 0.2
--pca 10
```

### E. Format GAPIT

PLINK produit un fichier additif :

```bash
plink --recode A
```

Puis le script R prépare :

```text
results/GAPIT_inputs/myY.tsv
results/GAPIT_inputs/myGD.tsv
results/GAPIT_inputs/myGM.tsv
```

Le script impute automatiquement les valeurs manquantes dans `myGD` par la moyenne du SNP. Cela corrige l'erreur GAPIT fréquent du aux données manquantes :

```text
Missing data is not allowed for numerical genotype data
```

### F. Modèles GAPIT testés

Le pipeline teste :

```r
GLM
MLM
CMLM
FarmCPU
BLINK
```

vous pouvez modifier la liste dans `scripts/config.R`.

---

## 7. Résultats attendus

Les résultats seront générés dans :

```text
results/GAPIT_results/
results/summary/
figures/
```

À examiner :

- Manhattan plots
- QQ plots
- tables de SNP significatifs
- seuil Bonferroni
- seuil suggestif `1 / nombre de SNP`
- comparaison GLM / MLM / FarmCPU / BLINK

---

## 8. Interprétation rapide

- **GLM** : modèle simple, sensible à la structure de population.
- **MLM / CMLM** : modèles mixtes intégrant kinship et/ou structure.
- **FarmCPU** : utile en GWAS végétal, améliore souvent la puissance.
- **BLINK** : modèle rapide et puissant, souvent pertinent pour panels de plantes.

Si le QQ plot montre une forte inflation globale, augmente le nombre de PC ou privilégie MLM/FarmCPU/BLINK.

---

## 9. Conseils spécifiques au blé

- Vérifie que les chromosomes sont cohérents. Ici, ils sont numériques.
- Si tu utilises 1A, 1B, 1D, garde `--allow-extra-chr`.
- Ne filtre pas HWE automatiquement.
- Le fichier phénotype doit correspondre exactement aux noms des lignées.
- Pour une publication, il faudra veiller à remplace le phénotype simulé par une vraie mesure et ajouter une étape d'annotation des SNP candidats.

---

## 10. Commande complète en une fois

```bash
bash scripts/01_qc_plink.sh && \
bash scripts/02_pca_and_recode_plink.sh && \
Rscript scripts/03_qc_pca_plots.R && \
Rscript scripts/04_prepare_gapit_inputs.R && \
Rscript scripts/05_run_gapit_models.R && \
Rscript scripts/06_collect_significant_snps.R
```

---

## 11. Licence et citation

https://github.com/marianokpatenon
pipeline pédagogique/reproductible.

Logiciel : PLINK [version]
Auteurs : Shaun Purcell, Christopher Chang
URL : www.cog-genomics.org/plink/1.9/
Chang CC, Chow CC, Tellier LCAM, Vattikuti S, Purcell SM, Lee JJ (2015) PLINK de deuxième génération : relever le défi des ensembles de données plus grands et plus riches

GAPIT: https://zzlab.net/GAPIT/index.html
=======
# wheat-gwas_pipeline_complete
Ensemble de script (workflow) pour une analyse complete de GWAS_Blé
>>>>>>> 8d831f8f7ca423d893dbd9a419074a670664d54e
