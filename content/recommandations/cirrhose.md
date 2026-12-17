+++
id = "01a250fa-6953-7719-972d-786d25afd72e"
title = "Cirrhose"
prefix = "la "
description = "Recommandations pour le diagnostic et la prise en charge de la cirrhose. Echographie abdominale, élastométrie, hépatologue, mesures d'hépatoprotection, complications"
synonyms = []
auteurs = ["Jean-Baptiste FRON"]
date = "2026-12-07T09:58:38+01:00"
publishdate = "2026-12-15"
lastmod = "2026-12-15"
specialites = ["hépato-gastro-entérologie"]
annees = "2026"
sources = ["ACG", "HAS"]
tags = ["alcool", "dépistage", "diabète", "EOGD", "EPS", "ferritine", "hépatite", "obésité", "risque cardiovasculaire", "vaccin"]
english = ["Cirrhosis"]
sctid = "19943007"
icd10 = ["K74.6"]
image = true
imageSrc = "Volumineuse ascite et dilatation des veines collatérales signant une hypertension portale au cours d'une cirrhose décompensée. James Heilman, MD, CC BY-SA 3.0, via Wikimedia Commons"
rank = "ok"
writing = "ok"
todo = "flow > Kanban"
+++

{{%article-summary%}}

- La cirrhose est une hépatopathie grave liée à une fibrose. Les principales causes sont l'alcool, l'hémochromatose, les hépatite chroniques B et C, la stéatopathie métabolique
- La cirrhose est très longtemps asymptomatique (dite << compensée >>) et doit donc être dépistée chez les sujets à risque (hépatite chronique, usage nocif d'alcool...)
- Les signes cliniques de cirrhose sont ceux de l'hypertension portale (ascite, splénomégalie, dilatation des veines abdominales...), de l'insuffisance hépatocellulaire (angiomes stellaires, érythrose palmaire, ictère, encéphalopathie hépatique...)
- Le bilan de la suspicion de cirrhose comprend le bilan hépatique total avec TP, facteur V, ferritine, albumine et élastométrie, ainsi que le bilan étiologique et des complications
- L'avis spécialisé hépatologique est systématique en cas de suspicion de cirrhose ou de facteurs de risque
- La prise en charge de la cirrhose comprend un suivi spécialisé, un traitement étiologique éventuel (antiviral), les mesures d'hépatoprotection (arrêt de l'alcool et des toxiques, adaptation des médicaments, vaccinations...) et le dépistage des complications (CHC, varices, encéphalopathie)

{{%/article-summary%}}
{{%collapse "Définition" %}}

Cirrhose
: Fibrose hépatique ayant une définition histologique avec une désorganisation globale de l'architecture du foie, causée par une fibrose annulaire délimitant des nodules d'hépatocytes en amas, appelés nodules de régénération. Les lésions sont partiellement réversibles après l'arrêt de l'inflammation.
: Plusieurs maladies chroniques du foie peuvent aboutir à la cirrhose (généralement après 10 à 20 ans).
: La cirrhose est fréquente en France (prévalence ~0,25 %), avec 500.000 au stade avancé (stade F3 et cirrhose) et 16.000 décès annuels.

L'hypertension portale est responsable de saignements digestifs par rupture de varices œsophagiennes (RVO), gastriques ou ectopiques, ou gastropathie d'hypertension portale. Des ulcères gastro-duodénaux sont aussi fréquemment associés.

### Abréviations

ACG
: {{%lang%}}American College of Gastroenterology{{%/lang%}}

AEG
: altération de l'état général

AFP
: alpha-fœtoprotéine

EH
: encéphalopathie hépatique

HAS
: Haute Autorité de Santé

MFLA
: maladie hépatique du foie liée à l'alcool

TIPS
: {{%lang%}}transjugular intrehepatic portosystemic shunt{{%/lang%}}

VH
: virus de l'hépatite (A, B, C, D...)

VO
: varice œsophagienne
{.dl-inline}

{{% /collapse %}}
{{%collapse "Étiologie" %}}

Les principales causes de cirrhose sont la consommation excessive d'alcool, les hépatites chroniques B et C, la stéatopathie métabolique et l'hémochromatose génétique.

### Causes fréquentes de cirrhose

| Cause | Arguments diagnostiques |
| --- | --- |
| [Alcool]({{% relref "sevrage-alcool.md" %}}) | Consommation, rapport ASAT/ALAT > 2, GGT élevées et PAL subnormales |
| [Hémochromatose génétique]({{% relref "hemochromatose.md" %}}) | Hyperferritinémie, CST > 45 %, mutation C282Y |
| [Hépatite chronique B]({{% relref "hepatite-b.md" %}}) | AgHBs+, PCR VHB+ |
| [Hépatite chronique C]({{% relref "hepatite-c.md" %}}) | anti-VHC+, PCR VHC+ |
| [Stéatopathie métabolique]({{% relref "steatose-hepatique-et-nash.md" %}}) | Surpoids, diabète type 2, hypertension artérielle, dyslipidémie |
{caption="Principales causes de cirrhose. CDU-HGE" class="table-wrap"}

### Causes moins fréquentes de cirrhose

| Cause | Arguments diagnostiques |
| --- | --- |
| [Cholangite biliaire primitive]({{% relref "cholangite-biliaire-primitive.md" %}}) | Femme +40 ans, auto-immunité, cholestase, anti-mitochondries |
| [Cholangite sclérosante primitive]({{% relref "cholangite-sclerosante-primitive.md" %}}) | MICI, cholestase, bili-IRM |
| Cirrhose biliaire secondaire | Antécédent d'obstacle prolongé sur les voies biliaires |
| [Hépatite auto-immune]({{% relref "hepatite-autoimmune.md" %}}) | Cytolyse, IgG, AAN, anti-muscle lisse |
| Hépatite chronique B-Delta | AgHBs, anti-VHD, PCR VHD+ |
| Syndrome de Budd-Chiari | Pathologie prothrombotique, images d'obstruction des veines hépatiques |
{caption="Causes moins fréquentes de cirrhose. CDU-HGE" class="table-wrap"}

{{% /collapse %}}
{{%collapse "Clinique" %}}

> [!INFO]
> Le diagnostic de cirrhose est le plus souvent posé sur un ensemble d'arguments clinico-bio-morphologiques.

La cirrhose est très longtemps **asymptomatique** (dite << compensée >>).

### Interrogatoire

- Antécédents  
  Hospitalisations, maladie chronique du foie (alcool, MASLD, VHB, VHC, hémochromatose, maladie rare), insuffisance d'organe, {{< modal-btn modal-metabolique >}}syndrome métabolique{{< /modal-btn >}} ([hypertension]({{% relref "hypertension-arterielle.md" %}}), [diabète]({{% relref "diabete-type-2.md" %}}), [dyslipidémie]({{% relref "dyslipidemie.md" %}})), MICI.
- **Facteurs de risque d'hépatopathie**: [hépatite virale](/tags/hepatite/), transfusion, tatouage, drogues IV, [alcool]({{% relref "sevrage-alcool.md" %}}), {{< modal-btn modal-metabolique >}}syndrome métabolique{{< /modal-btn >}}, [diabète](/tags/diabete/)
- Expositions sexuelles ou sanguines à risque, drogues IV
- Traitements en cours
- Tabagisme
- **Rechercher un mésusage de l'alcool**: {{< modal-btn modal-auditc >}}questionnaire AUDIT-C{{< /modal-btn >}}
- Derniers bilans sanguins
- Symptômes
- **Symptômes d'alerte:** amaigrissement, asthénie, anorexie (AEG), douleurs de l'hypochondre droit

### Examen clinique

L'examen clinique peut être normal en cas de cirrhose compensée.

- Poids et variations, taille, **IMC**
- Périmètre abdominal
- Pression artérielle, fréquence cardiaque
- {{< modal-btn modal-rcv >}}Risque cardiovasculaire{{< /modal-btn >}}
- Palpation abdominale  
  Hépatomégalie, foie ferme et dur, bord inférieur tranchant, [splénomégalie]({{% relref "splenomegalie.md" %}}).
- **Signes de cirrhose:**
  - **Signes d'hypertension portale**  
    {{< clinique/hypertension-portale >}}
  - **Signes d'insuffisance hépatocellulaire**  
  {{< clinique/insuffisance-hepato-cellulaire >}}
  - **Syndrome hépato-rénal**  
    Ascite importante avec insuffisance rénale.
- Score de **Child-Pugh** (plus bas), score **{{< modal-btn modal-meld >}}MELD{{< /modal-btn >}}**
- Rechercher une **dénutrition**: surtout si IMC < 18,5 ou Child C.  
  Prévalence de 20 % quand compensée, 50 % si décompensée.
- État général: {{< modal-btn modal-OMS >}}score OMS/ECOG-PS{{< /modal-btn >}}
- À partir de 70 ans: dépistage gériatrique ({{< modal-btn modal-g8 >}}G8{{< /modal-btn >}}, VES13, FOG ...)

En cas de suspicion de cirrhose ou d'hépatopathie, l'avis spécialisé est systématique.

### Score de Child-Pugh

{{< scores/child-pugh >}}

{{% /collapse %}}
{{%collapse "Examens complémentaires" %}}

### Bilan de la suspicion de cirrhose ou d'hépatopathie

- NFS
- ASAT, ALAT, GGT, PAL, bilirubine totale
- TP, facteur V
- Ferritinémie
- Albumine
- ± Créatinine et DFG {{< modal-btn modal-ckd-epi >}}CKD-EPI{{< /modal-btn >}}, RAC
- **Échographie-doppler abdominale**
- **Élastométrie impulsionnelle** (ex. Fibroscan®)

> **NB.** Le bilan hépatique et l'échographie peuvent être faussement normaux (cirrhose compensée).

### Bilan complémentaire de la cirrhose

- **Bilan étiologique:**
  - Sérologies VHB, VHC
  - Si AgHBs+: sérologie VHD
  - Glycémie à jeun
  - Bilan lipidique
  - Si hyperferritinémie: coefficient de saturation de la transferrine (CST)
  - En cas de bilan sans orientation: anticorps anti-nucléaires (AAN), anti-muscle lisse, anticorps anti-mitochondries
  - Électrophorèse des protéines sériques
- **Bilan complémentaire de dépistage et prévention des complications:**
  - Alpha-fœtoprotéine (AFP)
  - Sérologie VHA
  - Vitamine D (*EASL*)
  - Ostéodensitométrie (lombaire et fémorale)
  - Si doute sur une encéphalopathie hépatique: électroencéphalogramme (EEG, *AFEF*)
  - Si encéphalopathie (hépatique): IRM cérébrale (*AFEF*)
  - **Endoscopie digestive haute**

Adresser à l'**hépatologue** toute personne suspecte de cirrhose avec le bilan initial et étiologique.

### Ponction-biopsie hépatique

La ponction-biopsie hépatique (PBH) est l'examen diagnostique de référence de la cirrhose, qui a une définition histologique, mais son caractère invasif la réserve à certaines indications (doute diagnostique, discordance des résultats, bilan étiologique difficile).

### Pour en savoir plus: signes de cirrhose aux examens

L'insuffisance hépatique se traduit par: une diminution des facteurs de coagulation (TP, facteur V), l'augmentation de l'INR, l'hypoalbuminémie et l'hyperbilirubinémie.

L'hypertension portale s'accompagne d'un hypersplénisme: thrombopénie, moins fréquemment leucopénie ou anémie.

Une hyperferritinémie peut être associée, non spécifique d'une étiologie.

L'échographie abdominale typique de cirrhose observe un foie aux contours irréguliers, une dysmorphie, une atrophie de certains secteurs (lobe droit surtout) et d'autres secteurs hypertrophiées (lobe gauche surtout).

L'hypertension portale a pour signes échographiques une splénomégalie et des voies de dérivation porto-caves.

{{% /collapse %}}
{{%collapse "Dépistage" %}}

Le **dépistage** de la cirrhose par **élastométrie** est recommandé chez les sujets à risque:

- Hépatite B (*AFEF*)  
  Au diagnostic, puis tous les 1 à 3 ans (avis spécialisé).
- Hépatite C (ou Fibrotest ou Fibromètre -- *AFEF*)  
  Au diagnostic, puis en cas de cirrhose (*AFEF*).
- Hommes buvant +50 unités d'alcool par semaine depuis plusieurs semaines
- Femmes buvant +35 unités d'alcool par semaine depuis plusieurs semaines
- Maladie hépatique du foie liée à l'alcool (MFLA)
- MASLD, au diagnostic (ou NAFLD Fibrosis Score, Fibrotest, Fibromètre, ELF -- *AFEF*), puis tous les 1 à 3 ans (avis spécialisé)

> -- *NICE 2023*

{{% /collapse %}}
{{%collapse "Traitement de la cirrhose" %}}

> [!INFO]
> La prise en charge de la cirrhose compensée consiste à prévenir les complications. En cas de cirrhose décompensée, elle vise à restaurer une cirrhose compensée de façon durable.

Le suivi de la cirrhose est toujours spécialisé par l'hépatologue, comprend l'ensemble des mesures d'hépatoprotection et les traitements adaptés à l'étiologie.

En cas d'hépatite virale B (± D) ou C, un antiviral est utilisé.

### Mesures générales (hépatoprotection)

- Suivi
  - Alcool, IMC
  - Biologique: NFS, bilan hépatique, bilirubine totale, TP, INR, albumine, ionogramme, créatinine, glycémie à jeun
- **Dépistage des complications**
  - Encéphalopathie hépatique, IHC, HTP
  - [Carcinome hépatocellulaire]({{% relref "carcinome-hepatocellulaire.md" %}}) (CHC) semestriel (alpha-fœtoprotéine et échographie)
  - Endoscopies digestives hautes (au moins tous les 3 ans)
  - Scores: [Child-Pugh]({{% relref "child-pugh.md" %}}), {{< modal-btn modal-meld >}}MELD{{< /modal-btn >}} (semestriel)
- **Mode de vie**
  - **[Sevrage alcoolique]({{% relref "sevrage-alcool.md" %}})** définitif
  - [Sevrage tabagique]({{% relref "arret-tabac.md" %}})
  - Arrêt de tous les toxiques
  - **Suivi diététique**/nutritionniste, contrôle du poids, protéines 1,2-1,5 g/kg/j
  - Activité physique adaptée
- Adaptation des médicaments
- Éviction des sédatifs
- [Évaluation calcium]({{% relref "apports-calcium.md" %}})-vitamine D, ostéodensitométrie tous les 2-3 ans (*EASL 2019*)
- Vaccinations: hépatite A, hépatite B (suggérée), pneumocoque, grippe/covid, VRS (+50 ans)
- En l'absence de complication sévère: participation au dépistage organisé des cancers
- Soutien psychologique
- Information du patient: [guide SNFGE](https://www.snfge.org/grand-public/maladies-digestives/cirrhose), [guide Inserm](https://www.inserm.fr/dossier/cirrhose/)
- Association de patients: [SOS Hépatites](https://soshepatites.org), [albi](https://albi-france.org) (maladies inflammatoires), [TRANSHEPATE](https://www.helloasso.com/associations/transhepate)
- Déclarer l'[ALD 6]({{% relref "affection-longue-duree.md" %}})

### Prise en charge des complications de la cirrhose

- **Ascite** et œdèmes
  - Régime hyposodé (5 g/j) prolongé, diurétique spironolactone ± furosémide, ionogramme, TIPS si réfractaire
  - Ponction > 5 L: perfusion d'albumine (6-8 g/L retiré) conseillée (*ACG*)
  - Ponction ≤ 5 L: l'albumine peut être réservée à certains cas (hyponatrémie, insuffisance rénale -- *ACG*)
  - Infection de liquide d'ascite: urgence
- **Encéphalopathie hépatique**
  - Minime: **[lactulose](https://base-donnees-publique.medicaments.gouv.fr/medicament/60155329/extrait#tab-rcp)**/(lactitol) suggéré avec réévaluation sous 4-8 semaines (*ACG*)
  - Si insuffisant: suggestion d'associer la **rifaximine** (prescription spécialisée; *ACG*)
  - Sévère: urgence vitale
- **Hypertension portale**  
    Prévention des hémorragies digestives, dépistage endoscopique des varices œsophagiennes, TIPS.
  - Compensée: bêtabloquant carvédilol suggéré (*ACG*), propranolol à défaut (*NICE*)
  - Varices œsophagiennes à risque élevé de rupture: bêtabloquant carvédilol 12,5 mg/j ou ligature des varices (*ACG*), propranolol à défaut (*NICE*)
  - Saignements digestifs hauts: urgence vitale, antibioprophylaxie pendant 2-3 jours suggérée (*ACG*)
- **Après décompensation avec hospitalisation**
  - Suivi rapproché

### Transplantation hépatique

La **transplantation hépatique** (ou greffe de foie) est indiquée en cas d'hépatopathie grave, de cirrhose avancée ou pour certains cas de carcinome hépatocellulaire.

{{% /collapse %}}
{{%sources%}}

- [Tapper EB, et al. ACG Clinical Guideline: Preventive Care for Patients With Cirrhosis. Am J Gastroenterol. 2026.](https://pmc.ncbi.nlm.nih.gov/articles/PMC13836221/)
- [HAS. ALD 6 - Cirrhoses alcooliques. Actes et prestations Affection de longue durée. 2024.](https://www.has-sante.fr/jcms/c_718958/fr/ald-n-6-cirrhoses-alcooliques)
- [NICE. Cirrhosis in over 16s: assessment and management. NICE guideline. 2023.](https://www.nice.org.uk/guidance/ng50)
- [Bureau C, et al; AFEF. Recommandations TIPS: indications et modalités. 2023.](https://afef.asso.fr/recommandation/recommandations-tips-indications-et-modalites/)
- {{< references/college-gastro >}}
- {{< references/afef-foie-non-invasif >}}
- [Dharancy S, et al; AFEF. Indications de la transplantation hépatique chez l'adulte et l'enfant - Recommandations d'experts 2018. Hépato-Gastro et Oncologie digestive. 2020.](https://afef.asso.fr/recommandation/recommandations-afef-sur-indications-de-transplantation-hepatique-chez-ladulte-et-lenfant/)
- [Thabut D, et al; AFEF. Diagnostic et prise en charge de l'encéphalopathie hépatique sur cirrhose. Recommandations formalisées d'experts. 2019.](https://afef.asso.fr/recommandation/recommandations-afef-sur-diagnostic-et-prise-en-charge-de-lencephalopathie-hepatique-sur-cirrhose/)
- [European Association for the Study of the Liver. EASL Clinical Practice Guidelines on nutrition in chronic liver disease. J Hepatol. 2019.](https://pmc.ncbi.nlm.nih.gov/articles/PMC6657019/)
- [HAS. Critères diagnostiques et bilan initial de la cirrhose non compliquée. 2008.](https://www.has-sante.fr/jcms/c_476486/fr/criteres-diagnostiques-et-bilan-initial-de-la-cirrhose-non-compliquee)
- [HAS. Surveillance des malades atteints de cirrhose non compliquée et prévention primaire des complications. 2007.](https://www.has-sante.fr/jcms/c_606530/fr/surveillance-des-malades-atteints-de-cirrhose-non-compliquee-et-prevention-primaire-des-complications)
- [HAS. Prise en charge des complications chez les malades atteints de cirrhose. 2007.](https://www.has-sante.fr/jcms/c_606527/fr/prise-en-charge-des-complications-chez-les-malades-atteints-de-cirrhose)
- [Collège des enseignants de médecine intensive réanimation (CEMIR). Décompensation de cirrhose. (PDF)](https://www.ce-mir.fr/files/medias/documents/54.%20D%C3%A9compensation%20de%20cirrhose.pdf)
- {{< references/aderim >}}

### Bibliographie en attente

- [European Association for the Study of the Liver. EASL Clinical Practice Guidelines on acute-on-chronic liver failure. J Hepatol. 2023.](https://pubmed.ncbi.nlm.nih.gov/37364789/) (payant)
- [European Association for the Study of the Liver. EASL Clinical Practice Guidelines for the management of patients with decompensated cirrhosis. J Hepatol. 2018.](https://pubmed.ncbi.nlm.nih.gov/29653741/) (payant)
- [Vilstrup H, et al. Hepatic encephalopathy in chronic liver disease: 2014 Practice Guideline by the American Association for the Study of Liver Diseases and the European Association for the Study of the Liver. Hepatology. 2014.](https://pubmed.ncbi.nlm.nih.gov/25042402/) (payant)
- [European Association for the Study of the Liver. EASL clinical practice guidelines on the management of ascites, spontaneous bacterial peritonitis, and hepatorenal syndrome in cirrhosis. J Hepatol. 2010.](https://pubmed.ncbi.nlm.nih.gov/20633946/) (payant)

{{%/sources%}}
{{% modal title="Le syndrome métabolique" id="modal-metabolique"%}}

{{< clinique/syndrome-metabolique >}}

{{% /modal %}}
{{% modal title="Questionnaire AUDIT-C" id="modal-auditc"%}}

{{< scores/audit-c >}}

{{% /modal %}}
{{% modal title="Risque cardiovasculaire selon ESC 2025" id="modal-rcv"%}}

{{< clinique/risque-cardiovasculaire >}}

{{% /modal %}}
{{% modal title="État général OMS" id="modal-OMS"%}}

{{< scores/oms-ecogps >}}

{{% /modal %}}
{{% modal title="Score G8" id="modal-g8"%}}

{{< scores/g8 >}}

{{% /modal %}}
{{% modal title="Score MELD" id="modal-meld"%}}

{{< scores/meld >}}

{{% /modal %}}
