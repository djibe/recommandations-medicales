+++
id = "0190e8bc-6323-7c40-ae9f-45fdac740ee2"
title = "Asthme de l'adulte et de l'enfant de plus de 6 ans"
prefix = "l'"
titleSeo = "Asthme adulte et enfant"
description = "Recommandations pour le traitement de l'asthme. Contrôle de l'asthme Asthma Control Test, EFR, salbutamol, traitement de fond corticoïde inhalé, plan d'action"
longHtml = true
synonyms = ["Exacerbation d'asthme", "crise d'asthme"]
auteurs = ["Jean-Baptiste FRON"]
date = "2021-06-21T10:56:00+02:00"
publishdate = "2021-06-29"
lastmod = "2025-10-12"
specialites = ["allergologie", "pneumologie"]
annees = "2024"
sources = ["SP2A", "GINA", "ERS", "SPLF"]
tags = ["AINS", "allergie", "asthme", "atopie", "dyspnée", "tabac", "toux", "vaccin"]
english = ["Asthma"]
sctid = "195967001"
icd10 = ["J45", "J45.9", "J46"]
image = true
imageSrc = "Illustration de l'asthme par brgfx / Freepik"
rank = "ok"
todo = "CSI + ARL, plan d'action, Prescrire asthme fiche patient, https://asthme-allergies.org/, https://eaaci.org/guidelines-position-papers/exercise-recommendations-and-practical-considerations-for-asthma-management-an-eaaci-position-paper/"
flowchart = true
+++

{{%article-summary%}}

- Bannir le terme de << bronchite asthmatiforme >>, l'asthme est une maladie chronique
- Éviction du tabac et de la cigarette électronique, enquête sur les allergènes et contrôle de l'atopie (rhinite allergique, eczéma)
- Diagnostic de certitude de l'asthme par symptômes évocateurs répétés et spirométries/EFR concluantes
- Exacerbation asthmatique
  - Adulte: le débit expiratoire de pointe (DEP) est toujours répété 3 fois de suite
  - Le plan d'action de l'asthme doit être écrit
  - 80 % ne savent pas utiliser l'inhalateur (*GINA 2022*): une chambre d'inhalation est préconisée
  - Traitement de la crise d'asthme: bronchodilatateur de courte durée d'action {{< modal-btn modal-ttt-baca >}}BACA{{< /modal-btn >}} ou {{< modal-btn modal-ttt-laba-csi >}}formotérol + CSI{{< /modal-btn >}} (béclométasone ou budésonide)
  - Salbutamol chez l'enfant: 1 bouffée/2 kg (de 4 à 15) toutes les 20 minutes pendant 1 heure, avis médical urgent si persistance  
  avec prednisone 40-50 mg/j pendant 5 à 7 jours (enfant: 1-2 mg/kg -- max 40 mg/j -- pendant 3-5 jours)
- Asthme en état stable
  - Maîtrise de l'asthme: {{< modal-btn modal-score-act >}}questionnaire *ACT™*{{< /modal-btn >}} après 12 ans à chaque consultation, ou symptômes (diurnes, nocturnes, effort, exacerbations, consommation)
  - Épreuves fonctionnelles respiratoires (EFR) 1-3 fois par an
  - Traitements de fond de l'asthme: {{< modal-btn modal-ttt-csi >}}CSI faible dose{{< /modal-btn >}} pour tous. Pour un asthme parfaitement contrôlé sans traitement: {{< modal-btn modal-ttt-laba-csi >}}formotérol + CSI{{< /modal-btn >}} en cas de symptômes après 12 ans
  - Décroissance: par paliers de 25-50 % si parfaitement contrôlé pendant 3 mois jusqu'à {{< modal-btn modal-ttt-csi >}}CSI faible dose{{< /modal-btn >}} voire {{< modal-btn modal-ttt-laba-csi >}}formotérol + CSI{{< /modal-btn >}} en cas de symptômes
  - Vaccination grippe annuelle; {{< modal-btn modal-vaccin-pneumocoque >}}vaccin pneumocoque polysaccharidique{{< /modal-btn >}} chez l'adulte et l'enfant avec ALD asthme
- [Vidéos des techniques d'inhalation](https://splf.fr/videos-zephir/) des bronchodilatateurs

Pour la pratique: [modèle de PAI de l'asthme 6-12 ans](/print/pai-asthme.pdf) et [+12 ans](/print/pai-asthme+12.pdf) (PDF) et [annuaire des Écoles de l'asthme](https://asthme-allergies.org/liste-officielle-ecoles-de-lasthme-france/).

Chapitres liés: [corticoïdes inhalés]({{% relref "corticoides-inhales.md" %}}) (CSI), [rhinite allergique]({{% relref "rhinite-allergique.md" %}}), [BPCO]({{% relref "bronchopneumopathie-chronique-obstructive.md" %}})

{{%/article-summary%}}

<div class="card card-hover card-tab my-3 my-xl-5" id="card-asthme-util">
<ul class="nav nav-tabs nav-justified mb-4" role="tablist">
  <li class="nav-item" role="presentation"><button type="button" class="nav-link" id="nav-tab-suivi" data-toggle="tab" data-target="#nav-asthme-suivi" role="tab" aria-controls="nav-asthme-suivi">Suivi</button></li>
  <li class="nav-item" role="presentation"><button type="button" class="nav-link active" id="nav-tab-stade1" data-toggle="tab" data-target="#nav-asthme-stade1" role="tab" aria-controls="nav-asthme-stade1" aria-selected="true">Stade 1</button></li>
  <li class="nav-item" role="presentation"><button type="button" class="nav-link" id="nav-tab-stade2" data-toggle="tab" data-target="#nav-asthme-stade2" role="tab" aria-controls="nav-asthme-stade2" aria-selected="false">Stade 2</button></li>
  <li class="nav-item" role="presentation"><button type="button" class="nav-link" id="nav-tab-stade3" data-toggle="tab" data-target="#nav-asthme-stade3" role="tab" aria-controls="nav-asthme-stade3" aria-selected="false">Stade 3</button></li>
  <li class="nav-item" role="presentation"><button type="button" class="nav-link" id="nav-tab-stade4" data-toggle="tab" data-target="#nav-asthme-stade4" role="tab" aria-controls="nav-asthme-stade4" aria-selected="false">Stade 4</button></li>
  <li class="nav-item" role="presentation"><button type="button" class="nav-link" id="nav-tab-stade5" data-toggle="tab" data-target="#nav-asthme-stade5" role="tab" aria-controls="nav-asthme-stade5" aria-selected="false">Stade 5</button></li>
</ul>
<div class="card-body tab-content">
<div class="tab-pane fade" id="nav-asthme-suivi" role="tabpanel" aria-labelledby="nav-tab-suivi">

- Tabagisme, allergènes, moisissures
- Traitements en cours, consommation
- Contrôle de l'asthme, symptômes:
  - À partir de 12 ans: {{< modal-btn modal-score-act >}}Asthma Control Test™ (ACT){{< /modal-btn >}}
  - 4-11 ans: {{< modal-btn modal-score-cact >}}Childhood ACT (C-ACT){{< /modal-btn >}} ou l'ACQ
  - Ou à l'interrogatoire: symptômes diurnes, nocturnes, sommeil, activités scolaires, sportives
- Reconnaissance des symptômes (oppression, dyspnée, toux, sifflements); mesure du DEP 3 fois de suite (adulte)
- Observance, [technique d'inhalation](https://splf.fr/videos-zephir/) et effets indésirables
- Asthme persistant: EFR au moins annuelles
- Enfant:
  - Bilan allergologique fait
  - Privilégier aérosol-doseur avec chambre d'inhalation sans masque
  - [PAI de l'asthme 6-12 ans](/print/pai-asthme.pdf) (*SP2A/AFPA/... 2025*) et [+12 ans](/print/pai-asthme+12.pdf)
  - Vaccination antigrippale annuelle
- Plan d'action connu et remis
- Activité physique quotidienne

</div>
<div class="tab-pane fade show active" id="nav-asthme-stade1" role="tabpanel" aria-labelledby="nav-tab-stade1">

- {{< modal-btn modal-asthme-intermittent-enfant >}}Asthme intermittent{{< /modal-btn >}} à **6-11 ans**: {{< modal-btn modal-ttt-baca >}}Bronchodilatateur de courte durée{{< /modal-btn >}} (BACA) en cas de besoin  
  \+ selon *GINA*: {{< modal-btn modal-ttt-csi >}}corticoïde inhalé{{< /modal-btn >}} (CSI) faible dose concomitant.
- **12-17 ans:** {{< modal-btn modal-ttt-laba-csi >}}Formotérol + budésonide{{< /modal-btn >}} moyenne dose 1 inhalation si besoin (max 12/j)
- **Adulte:** {{< modal-btn modal-ttt-laba-csi >}}Formotérol + CSI{{< /modal-btn >}} (béclométasone ou budésonide) moyenne dose 1 inhalation si besoin

</div>
<div class="tab-pane fade" id="nav-asthme-stade2" role="tabpanel" aria-labelledby="nav-tab-stade2">

- **6-11 ans:** {{< modal-btn modal-ttt-csi >}}CSI faible dose{{< /modal-btn >}} matin et soir, {{< modal-btn modal-ttt-baca >}}BACA si besoin{{< /modal-btn >}}  
  Dès symptômes diurnes > 1 j/mois.
- **12-17 ans:** {{< modal-btn modal-ttt-laba-csi >}}Formotérol + budésonide{{< /modal-btn >}} moyenne dose 1 inhalation si besoin (max 12/j)
- **Adulte:** {{< modal-btn modal-ttt-laba-csi >}}Formotérol + CSI{{< /modal-btn >}} (béclométasone/budésonide) moyenne dose 1 inhalation si besoin

</div>
<div class="tab-pane fade" id="nav-asthme-stade3" role="tabpanel" aria-labelledby="nav-tab-stade3">

- **6-11 ans:** {{< modal-btn modal-ttt-laba-csi >}}LABA + CSI{{< /modal-btn >}} faible dose OU {{< modal-btn modal-ttt-csi >}}CSI dose moyenne{{< /modal-btn >}}, {{< modal-btn modal-ttt-baca >}}BACA si besoin{{< /modal-btn >}}  
  \+ Suivi semestriel et avis pneumopédiatrique (*SP2A*)
- **12-17 ans:** {{< modal-btn modal-ttt-laba-csi >}}Formotérol + budésonide{{< /modal-btn >}} faible dose matin et soir et 1 inhalation si besoin (max 12/j)
- **Adulte:** {{< modal-btn modal-ttt-laba-csi >}}Formotérol + CSI{{< /modal-btn >}} (béclométasone/budésonide) faible dose x 1-2/j et 1 inhalation si besoin

</div>
<div class="tab-pane fade" id="nav-asthme-stade4" role="tabpanel" aria-labelledby="nav-tab-stade4">

**Suivi pneumologique** et:

- 6-11 ans: {{< modal-btn modal-ttt-laba-csi >}}LABA + CSI{{< /modal-btn >}} moyenne dose, {{< modal-btn modal-ttt-baca >}}BACA si besoin{{< /modal-btn >}}
- 12-17 ans: {{< modal-btn modal-ttt-laba-csi >}}Formotérol + budésonide{{< /modal-btn >}} moyenne dose 2 inhalations matin et soir et 1 inhalation si besoin (max 12/j)
- **Adulte:** {{< modal-btn modal-ttt-laba-csi >}}Formotérol + CSI{{< /modal-btn >}} (béclométasone/budésonide) moyenne dose 2 inhalations matin et soir et 1 inhalation si besoin

</div>
<div class="tab-pane fade" id="nav-asthme-stade5" role="tabpanel" aria-labelledby="nav-tab-stade5">

Stade 5 = suivi en ==centre de référence== de l'asthme uniquement

- 6-11 ans: avis spécialisé
- 12-17 ans: {{< modal-btn modal-ttt-laba-csi >}}Formotérol + budésonide{{< /modal-btn >}} moyenne dose 2 inhalations matin et soir (voire plus) et 1 inhalation si besoin (max 12/j), {{< modal-btn modal-ttt-lama >}}tiotropium{{< /modal-btn >}}
- **Adulte:** {{< modal-btn modal-ttt-laba-csi >}}Formotérol + CSI{{< /modal-btn >}} (béclométasone/budésonide) moyenne dose (envisager forte) 2 inhalations matin et soir et 1 inhalation si besoin, ajouter {{< modal-btn modal-ttt-lama >}}tiotropium{{< /modal-btn >}}

</div>

### Stratégie de traitement de l'asthme à partir de 6 ans selon GINA et SP2A 2024. {.typography-body-2 .text-black-secondary .mt-3}

</div>
</div>

{{< odisse title="Taux de passage aux urgences pour asthme (France)" url="https://odisse.santepubliquefrance.fr/chart/embed/?dataChart=eyJ0aW1lc2NhbGUiOiJ5ZWFyIiwicXVlcmllcyI6W3siY2hhcnRzIjpbeyJhbGlnbk1vbnRoIjp0cnVlLCJ0eXBlIjoic3BsaW5lIiwiZnVuYyI6IkFWRyIsInlBeGlzIjoidGF1eF9wYXNzYWdlc19hc3RobWVfc2F1Iiwic2NpZW50aWZpY0Rpc3BsYXkiOnRydWUsImNvbG9yIjoiIzQxNTBmNSJ9XSwiY29uZmlnIjp7ImRhdGFzZXQiOiJhc3RobWUtcGFzc2FnZXMtYXV4LXVyZ2VuY2VzLWV0LWFjdGVzLXNvcy1tZWRlY2lucy1mcmFuY2UiLCJvcHRpb25zIjp7fX0sInhBeGlzIjoiZGF0ZV9jb21wbGV0IiwibWF4cG9pbnRzIjoiIiwidGltZXNjYWxlIjoibW9udGgiLCJzb3J0IjoiIn1dLCJhbGlnbk1vbnRoIjp0cnVlLCJkaXNwbGF5TGVnZW5kIjpmYWxzZSwic2luZ2xlQXhpcyI6dHJ1ZSwic2NpZW50aWZpY0Rpc3BsYXkiOmZhbHNlLCJ5UmFuZ2VNaW4iOiIwIn0%3D" >}}

{{%collapse "Définitions" %}}

Asthme
: Maladie respiratoire chronique des voies aériennes par hyperréactivité bronchique, inflammation et obstruction réversible des voies aériennes. Les symptômes sont peu spécifiques ([dyspnée](/tags/dyspnee/), [toux chronique]({{% relref "toux-chronique.md" %}}), sifflements respiratoires, oppression thoracique), leur fréquence et leur intensité varie avec le temps.  
Ils sont associés à une variabilité du débit expiratoire de pointe (DEP) par bronchoconstriction, épaississement de la paroi bronchique et production accrue de mucus.
: L'obstruction est objectivée par l'observation d'un trouble ventilatoire obstructif (TVO) réversible (partiellement ou complètement), à l'état basal ou après un test de provocation bronchique.
: Les principaux facteurs favorisants et entretenant ces anomalies sont les *infections virales*, les *allergies respiratoires* et les *irritants bronchiques*.
: *Asthme sévère*: nécessité de fortes doses de {{< modal-btn modal-ttt-laba-csi >}}CSI-LABA{{< /modal-btn >}} (*GINA 2021*)
: 340 millions de malades dans le monde, 4 millions en France (*SPF*) à l'origine de 60.000 séjours hospitaliers et 1000 décès annuels.  
Jusqu'à 30 % de diagnostics en excès.

Exacerbation d'asthme
: *ex* crise d'asthme
: Majoration des symptômes respiratoires habituels et de l'obstruction bronchique pendant plus de 48 heures (*SPLF 2015*). Parler de *poussée* avec le patient (*GINA 2019*).
: **Exacerbation dite sévère** si nécessite des corticoïdes oraux, un passage aux urgences ou une hospitalisation.

Maîtrise de l'asthme
: Elle correspond à 2 champs d'action: la {{< modal-btn modal-score-act >}}maîtrise des symptômes{{< /modal-btn >}} et celle des facteurs de risque de complications futures (exacerbations ++).

{{%warning%}}
Tout asthmatique peut avoir une exacerbation sévère (*GINA 2019*).

---

Bannir le terme de << bronchite asthmatiforme >>: l'asthme est une maladie chronique et les antibiotiques sont inappropriés (*SPLF 2015*).
{{%/warning%}}

### Abréviations

ACT
: {{%lang%}}Asthma Control Test™{{%/lang%}}

AIE
: asthme induit par l'exercice

BACA
: bêta₂-agoniste de courte durée d'action

CSI
: corticostéroïde inhalé (ou corticoïde inhalé)

CSO
: corticostéroïde oral (ou corticoïde oral)

DEP
: débit expiratoire de pointe

EFR
: exploration fonctionnelle respiratoire

EI
: effet indésirable

ERS
: {{%lang%}}European Respiratory Society{{%/lang%}}

FeNO
: fraction de monoxyde d'azote mesurée dans un débit de gaz expiré

GINA
: {{%lang%}}Global Initiative for Asthma{{%/lang%}}

ITA
: immunothérapie allergénique

ITSL
: immunothérapie par voie sublinguale

LABA
: bêta₂-agoniste de longue durée d'action

SC
: sous-cutané

SPLF
: Société de Pneumologie de Langue Française

SpO₂
: oxymétrie de pouls

TVO
: trouble ventilatoire obstructif

VEMS
: volume expiratoire maximal en une seconde
{.dl-inline}

{{% /collapse %}}
{{%collapse "Diagnostic différentiel" %}}

Diagnostic différentiel à étayer selon le terrain:

- [BPCO]({{% relref "bronchopneumopathie-chronique-obstructive.md" %}})
- [Insuffisance cardiaque]({{% relref "insuffisance-cardiaque-chronique.md" %}})
- Bronchite
- [Bronchiolite]({{% relref "bronchiolite.md" %}})
- [Coqueluche]({{% relref "coqueluche.md" %}})
- Rhinite
- Dilatation des bronches
- Mucoviscidose
- [Embolie pulmonaire]({{% relref "embolie-pulmonaire.md" %}})
- Pneumopathie interstitielle
- Syndrome d'hyperventilation
- [Reflux gastro-œsophagien]({{% relref "reflux-gastro-oesophagien.md" %}})
- [Obésité]({{% relref "obesite-adulte.md" %}})
- Pathologie ostéoarticulaire ou musculaire
- Dysfonction des cordes vocales

{{% /collapse %}}
{{%collapse "Signes de gravité" %}}

{{%warning%}}

### Signes de défaillance = asthme aigu grave

Appel du SAMU en présence chez l'adulte d'au moins un signe parmi:

- Fréquence cardiaque > 110/min
- Fréquence respiratoire ≥ 25/min ou pauses respiratoires
- Impossibilité de terminer les phrases en une inspiration
- DEP ≤ 50 % de la théorique ou de la meilleure valeur connue du patient
- SpO₂ < 92%
- Bradycardie
- Hypotension
- Silence auscultatoire
- Cyanose
- Confusion, coma
- Épuisement

> -- *ANAES 2004*

### Signes de lutte

- Parle avec des phrases
- Préfère la position assise qu'allongée
- Non agité
- Augmentation de la fréquence respiratoire
- Pouls > 100/min
- SpO₂ < 95%
- DEP > 50 % de la meilleure valeur connue

{{%/warning%}}

### Patients à risque de décès par asthme

Patients nécessitant un suivi médical et d'une éducation thérapeutique renforcés:

- Mauvais contrôle sur les 12 derniers mois  
  Hospitalisation, urgences, corticoïdes oraux.
- Antécédent d'asthme aigu grave avec intubation/VNI
- Absence de traitement par {{< modal-btn modal-ttt-csi >}}CSI faible dose{{< /modal-btn >}}, {{< modal-btn modal-observance >}}mauvaise observance{{< /modal-btn >}} du CSI
- Absence de plan d'action écrit contre l'asthme
- Consommation élevée de BACA avec ≥ 1 boîte d'équivalent salbutamol par mois
- Allergie alimentaire associée
- Antécédents de troubles psychiatriques ou psychosociaux

> -- *GINA 2019*

{{% /collapse %}}
{{%collapse "Contrôle de l'asthme" %}}

Suivi par le service **Sophia** de l'Assurance Maladie: {{<phone>}}0 809 400 040{{</phone>}}
{.alert .alert-info}

Revoir la *maîtrise de l'asthme* à chaque consultation:

1. Maîtrise des symptômes de l'asthme
    - Traitements en cours, consommation de bronchodilatateurs de courte durée (BACA) et corticoïdes oraux
    - +12 ans: {{< modal-btn modal-score-act >}}Asthma Control Test™ (ACT){{< /modal-btn >}}
    - Autosurveillance des symptômes (jour, nuit, réveils, effort) et du DEP
2. Contrôle des facteurs de risques modifiables
    - Réévaluation au moins tous les 2 ans (annuelle chez l'enfant)
    - {{< modal-btn modal-observance >}}Observance{{< /modal-btn >}} et [technique de prise des traitements](https://splf.fr/videos-zephir/)
    - Consommation de corticoïdes oraux
    - Plan d'action écrit contre l'asthme
    - Tabagisme
    - Exposition aux fumées  
      Sprays ménagers, fumée de tabac, échappements de véhicules, BTP, peintures, parfums, huiles essentielles.
    - Contrôle des allergènes  
      Pollens, poussière, literie avec textiles anti-acariens, éviction tapis-moquettes, animaux en extérieur, contrôle de l'humidité intérieure.
    - Confirmation des allergies alimentaires
    - Contrôle de comorbidités  
      [Rhinite allergique]({{% relref "rhinite-allergique.md" %}}), sinusite, [RGO]({{% relref "reflux-gastro-oesophagien.md" %}}), [obésité]({{% relref "obesite-adulte.md" %}}), anxiété, [dépression]({{% relref "depression.md" %}}).
    - Grossesse  
      Suivi toutes les 4-6 semaines et [supplémentation en vitamine D]({{% relref "vitamine-d.md" %}}) (*GINA 2021*).
    - Problèmes socio-économiques
    - EFR au moins annuelles

{{% /collapse %}}
{{%collapse "Critères diagnostiques" %}}

> [!WARNING]
> Ne pas utiliser un traitement d'épreuve pour affirmer le diagnostic.

Très haut sur et sous-diagnostic de la maladie asthmatique.

1. **Antécédents de variabilité des symptômes respiratoires**
    - Plusieurs symptômes parmi sifflement expiratoire, dyspnée, oppression thoracique et toux
    - Variation des symptômes en intensité et dans le temps
    - Apparition ou aggravation nocturne ou matinale
    - Déclenchement à l'activité physique, au rire, par les allergènes ou le froid
    - Déclenchement ou aggravation par des infections virales
2. **Observation d'une limitation variable du débit expiratoire**
    - Obtenir une courbe VEMS1/CVF inférieure à la normale (0,75 - 0,8 ; 0,85 chez l'enfant)
    - Réversibilité sous bronchodilatateurs (VEMS1 augmente de > 200 mL et > 12%)  
      Si non concluant: répéter en cas de symptômes, > 12h après l'interruption des médicaments (24h si action très prolongée) et la mesure du monoxyde d'azote dans l'air expiré (FeNO)
    - Augmentation du VEMS1 après 1 mois de CSI (VEMS1 augmente de > 12%)
    - La variabilité quotidienne moyenne du DEP diurne est > 10 % (> 13 % chez l'enfant)  
      Moyenne sur 1 ou 2 semaines.
    - Le diagnostic est d'autant plus probable si la variabilité est importante et fréquente
    - Il peut être nécessaire de répéter les tests lorsque les symptômes sont présents, en début de matinée ou après une interruption des bronchodilatateurs

> -- *GINA 2019*

Pour le diagnostic de 5 à 16 ans, l'*ERS 2021* recommande d'obtenir 2 examens objectifs concluants pour affirmer le diagnostic.

Documenter et consigner dans le dossier les données démontrant le diagnostic d'asthme.  
Réévaluer l'efficacité du traitement initial à 2-3 mois.

{{% /collapse %}}
{{%collapse "Clinique" %}}

### Interrogatoire

Interrogatoire policier pour rechercher des signes et symptômes d'asthme:

- Antécédents
  - **Allergiques**  
    Pollens, poussières, poils d'animaux, humidité-moisissures, acariens (tapis-moquettes), sulfites, insectes, substances végétales.
  - **Atopiques**  
    [Dermatite atopique]({{% relref "dermatite-atopique.md" %}}), [rhinite allergique]({{% relref "rhinite-allergique.md" %}}) (80%).
  - Exposition aux particules  
    Sprays ménagers, fumée de tabac, échappements de véhicules, BTP, peintures, parfums, huiles essentielles.
  - Respiratoires  
    Toux à l'effort par temps froid et sec ++.
  - Pathologies: [insuffisance cardiaque]({{% relref "insuffisance-cardiaque-chronique.md" %}}), [BPCO]({{% relref "bronchopneumopathie-chronique-obstructive.md" %}}).
- Antécédents familiaux  
  Atopiques, maladies respiratoires.
- Profession  
  - Chômage, boulangerie-pâtisserie, industrie alimentaire, coiffure, taxi, ambulance, auto-école, forain.  
  {{%class%}}15-20 % par exposition professionnelle (*SPF*){{%/class%}}
  -Amélioration en vacances
- [Tabac et cigarette électronique]({{% relref "arret-tabac.md" %}})  
  {{%class%}}La cigarette électronique aggrave les symptômes et les exacerbations (*GINA 2022*).{{%/class%}}
- Symptômes des 4 dernières semaines
  - Variabilité en intensité
  - Variabilité dans le temps  
    Aggravation la nuit ou au petit matin ++
  - **Toux spasmodique**
  - **Sibilants, wheezing répétés** voire à l'effort
  - **Dyspnée** ou gêne respiratoire
  - Oppression thoracique
  - Déclenchement par: infections virales, exercice, exposition aux allergènes/irritants, rire, pleurs.
- Limitation variable du débit expiratoire de pointe
- Diagnostic d'asthme
  - Posé par quel professionnel ?
  - Examens complémentaires
  - {{< modal-btn modal-score-act >}}Contrôle de l'asthme{{< /modal-btn >}}
  - Suivi médical
- Exacerbation  
  Facteur déclenchant parmi: virose, allergène, fumée, exercice, stress, traitement (bêtabloquant; aspirine ou AINS).

### Examen clinique

Mesure du DEP pour les personnes percevant mal leurs symptômes.  
{{%class%}}Meilleure des 3 mesures consécutives.{{%/class%}}

#### Examen lors d'une exacerbation (crise d'asthme)

Évaluation de la gravité en parallèle de l'administration de BACA avec chambre d'inhalation (4 à 10 bouffées/20 minutes pendant 1 heure), l'oxygénothérapie et la corticothérapie orale.

- Fréquence cardiaque
- Fréquence respiratoire
- ==SpO₂ cible 93-95 % (6-12 ans: 94-98 %)==  
  Surestimation possible chez le sujet à peau noire.
- Écarter une anaphylaxie
- Étayer un diagnostic différentiel: insuffisance cardiaque, corps étranger, [embolie pulmonaire]({{% relref "embolie-pulmonaire.md" %}})

{{% /collapse %}}
{{%collapse "Examens complémentaires" %}}

### Spirométrie avec test de réversibilité

Les épreuves fonctionnelles respiratoires (EFR) sont systématiques au diagnostic. Répéter la spirométrie 1 à 3 fois/an (*SPLF 2015*).

En cas d'EFR non concluantes de 5 à 16 ans: test du monoxyde d'azote dans l'air expiré (FeNo).

### Radiographie thoracique

==**Radiographie de thorax**== de face en inspiration systématique au diagnostic chez l'enfant (selon la *SP2A*, la *SFR* [n'est pas d'accord](https://aderim.radiologie.fr/pathologies/asthme)).

### Autres bilans

- NFS  
  Vérifier les [éosinophiles]({{% relref "hypereosinophilie.md" %}}) en cas d'asthme difficilement contrôlé (recherche [anguillulose]({{% relref "strongyloidose-anguillulose.md" %}}) quand ≥ 300/μL).
- Gaz du sang si: adulte avec VEMS < 50 %, discordance symptômes - VEMS

### Consultations spécialisées

- Enfant: ==**bilan allergologique** systématique== (*SP2A 2024*)  
  Acariens, graminées, chat ... avec immunothérapie allergénique (ITA) possible dès 5 ans (sauf asthme non contrôlé).
- Consultation ORL

{{% /collapse %}}
{{%collapse "Traitement de l'exacerbation" %}}

Reconnaissance de la crise d'asthme par le patient et application du *plan d'action*.

### Le plan d'action écrit

Le *Plan d'action* doit préciser:

- Les traitements de l'asthme habituels
- Quand et comment augmenter la dose de médicaments
- Quand commencer le traitement par corticoïdes oraux
- Quand et comment consulter

Il peut reposer sur les symptômes ou sur le DEP (adulte uniquement):

- Augmenter le médicament de secours: {{< modal-btn modal-ttt-baca >}}BACA{{< /modal-btn >}} ou {{< modal-btn modal-ttt-laba-csi >}}formotérol + CSI faible dose{{< /modal-btn >}}
  - Salbutamol chez l'enfant: 1 bouffée/2 kg (de 4 à 15) toutes les 20 minutes pendant 1 heure (*GRAPP*)  
    Si persistance à 1 heure: corticostéroïde oral (1-2 mg/kg -- max 40 mg) et avis médical urgent
  - Utiliser une chambre d'inhalation si adaptable sur le dispositif.
- Après 12 ans, augmenter le traitement de contrôle en cours:
  - {{< modal-btn modal-ttt-csi >}}CSI{{< /modal-btn >}}: quadrupler la dose
  - {{< modal-btn modal-ttt-laba-csi >}}Formotérol + CSI{{< /modal-btn >}}: quadrupler la dose (max 72 µg/j)  
    Si utilisé aussi comme traitement de secours: conserver la dose de fond, augmenter la dose en secours (max 72 µg/j)  
  - {{< modal-btn modal-ttt-laba-csi >}}Autre LABA + CSI{{< /modal-btn >}}: passer à la dose supérieure ou ajouter un {{< modal-btn modal-ttt-csi >}}CSI{{< /modal-btn >}} seul pour quadrupler la dose
- Corticoïdes oraux  
  - ==Adulte: prednisone 40-50 mg/j pendant 5-7 jours==
  - Enfant: prednisone 1-2 mg/kg/j (max 40 mg/j) pendant 3-5 jours

Consultation de suivi dans la semaine qui suit l'exacerbation.

> [!INFO]
> L'utilisation des {{< modal-btn modal-ttt-baca >}}BACA{{< /modal-btn >}} en spray avec une chambre d'inhalation a la même efficacité qu'en nébulisation. -- *SPLF 2015*

{{% /collapse %}}
{{%collapse "Traitement de fond de l'asthme" %}}

{{%info%}}
Demander à être suivi par le service **Sophia** de l'Assurance Maladie: {{<phone>}}0 809 400 040{{</phone>}}

Les corticoïdes inhalés (CSI) réduisent de façon marquée la fréquence et la gravité des symptômes de l'asthme ainsi que les risques d'exacerbation ou de décès causé par l'asthme (*GINA 2019*)
{{%/info%}}

Confirmer le diagnostic avant de démarrer un traitement, puis instaurer rapidement un traitement par corticoïde inhalé.

### Stratégie de traitement de l'asthme à partir de 6 ans selon GINA et SPLF 2024

Voir l'outil *[Stratégie de traitement de l'asthme](#card-asthme-util)* en début de page.

### Mesures générales de prise en charge de l'asthme

- Enfant:
  - Privilégier aérosol doseur avec chambre d'inhalation (sans masque si possible, 1 bouffée = 3 inspirations calmes -- *SP2A*)
  - Projet d'accueil individualisé pour l'asthme ([PAI en PDF](/print/pai-asthme.pdf))
- Suivi médical
  - tous les 3 à 12 mois
  - Par pneumologue quand asthme non contrôlé, exacerbations répétées (> 2/an) ou patient fumeur
  - En *centre spécialisé de l'asthme* pour l'asthme sévère non contrôlé
- **Maîtrise de l'asthme**
  - Sevrage tabagique
  - Toutes les mesures du *Contrôle de l'asthme* (voir partie dédiée plus haut)
  - **{{< modal-btn modal-ttt-csi >}}CSI faible dose{{< /modal-btn >}} pour tous** (même si BPCO associée, voir *Stratégie de traitement de l'asthme selon GINA*)
  - Toujours disposer de {{< modal-btn modal-ttt-baca >}}BACA{{< /modal-btn >}} de secours
  - Rappel du vaccin coqueluche
  - [Carte du patient asthmatique](https://asthme-allergies.org/carte-asthme-agir/)
  - Information du patient: [guide HAS: vivre avec un asthme (PDF)](https://www.has-sante.fr/upload/docs/application/pdf/2008-07/mieux_vivre_avec_son_asthme_2008-07-15_15-59-23_222.pdf) et [Ameli: Comprendre ma maladie & bien utiliser mon dispositif d'inhalation (PDF)](https://www.ameli.fr/sites/default/files/Documents/5358/document/asthme-bien-utiliser-dispositif-inhalation_assurance-maladie.pdf)
  - [Écoles de l'asthme](https://asthme-allergies.org/liste-officielle-ecoles-de-lasthme-france/)
- Mesures hygiéno-diététiques
  - Correction d'un surpoids
  - Activité physique quotidienne:
    - Traitement adapté si bronchoconstriction d'effort (BACA 5-20 minutes vaant le sport)
    - [Guide HAS (PDF)](https://www.has-sante.fr/upload/docs/application/pdf/2022-11/ap_fiche_asthme.pdf)
  - Déconditionnement à l'exercice: réhabilitation respiratoire en SSR
- Traitements à éviter  
  Bêtabloquants de façon relative, aspirine et AINS si hypersensibilité.
- Asthme professionnel  
  Déclarer la maladie professionnelle, médecin du travail, reclassement, RQTH.
- Association de patients: [Asthme & Allergies](https://asthme-allergies.org)

**NB.** Les purificateurs d'air n'ont pas prouvé d'amélioration du contrôle de l'asthme.

#### Asthme et ALD

Conditions de prise en charge à 100 % de l'asthme par l'[ALD n°14]({{% relref "affection-longue-duree.md" %}}):

- Adulte: asthme persistant sévère
  - Symptômes permanents, exacerbations fréquentes, asthme nocturne fréquent ou activité physique limitée par les symptômes
  - Variabilité du DEP > 30 % et VEMS/CV < 60 % théorique
  - Traitement d'entretien par LABA + CSI fortes doses
- Enfant: asthme persistant sévère
  - Persistance des symptômes et/ou anomalies EFR
  - Malgré LABA + CSI fortes doses

En cas d'ALD, vaccin grippe annuel (et {{< modal-btn modal-vaccin-pneumocoque >}}pneumocoque{{< /modal-btn >}}).

### Asthme non contrôlé

Asthme non-contrôlé = {{< modal-btn modal-score-act >}}Asthma Control Test™ < 20{{< /modal-btn >}}.  

Prise en charge de l'asthme non contrôlé:

- Augmentation d'un palier (stade supérieur)
- Vérifier le diagnostic d'asthme
- {{< modal-btn modal-observance >}}Vérifier l'observance{{< /modal-btn >}}
- Vérifier la [technique d'inhalation](https://splf.fr/videos-zephir/)
- Évaluer les croyances à l'égard de l'asthme et des médicaments

### Asthme parfaitement contrôlé

**Asthme parfaitement contrôlé sur les 3 derniers mois** (sans crise grave dans les 6 mois, EFR normales): discuter la décroissance vers la *dose minimale efficace* (sauf à l'**automne**). Paliers de 2-3 mois avec réévaluation par l'{{< modal-btn modal-score-act >}}Asthma Control Test™ (ACT){{< /modal-btn >}} à chaque consultation.

La décroissance du {{< modal-btn modal-ttt-csi >}}CSI{{< /modal-btn >}} peut se faire par paliers de 25-50 % jusqu'à une {{< modal-btn modal-ttt-csi >}}faible dose{{< /modal-btn >}} maintenue au long cours.

Éviter de conserver une dose élevée de CSI inhalé chez un patient durablement contrôlé en raison des effets indésirables.
{.alert .alert-info}

### Technique d'inhalation des bronchodilatateurs

{{< card-link-external title="Comprendre ma maladie & bien utiliser mon dispositif d'inhalation (PDF)" url="https://www.ameli.fr/sites/default/files/Documents/5358/document/asthme-bien-utiliser-dispositif-inhalation_assurance-maladie.pdf" subtitle="par Ameli" >}}

{{< card-link-external title="Vidéos pour la maîtrise des inhalateurs" url="https://splf.fr/videos-zephir/" subtitle="par la SPLF" >}}

{{< card-link-external title="Asthma education videos" url="https://ginasthma.org/asthma-education-videos/" subtitle="par le GINA" >}}

### Pour en savoir plus: Autres traitements de l'asthme

La prescription des biothérapies pour asthme sévère dépendent exclusivement du pneumologue:

- Modificateurs de leucotriènes  
  {{%class%}}Montélukast (EI: tics), pranlukast, zafirlukast, zileuton.{{%/class%}}
- Rhinite et allergie aux acariens: immunothérapie par voie sublinguale (ITSL)
- Anticorps anti-IgE {{%class%}}(omalizumab sous-cutané SC){{%/class%}}
- Anticorps anti-IL5 et IL5R  
  Mépolizumab SC, reslizumab IV, benralizumab SC.
- Anticorps anti-IL4R {{%class%}}(dupilumab SC possible chez le +6 ans){{%/class%}}
- Anticorps anti-TSLP (tezepelumab)

{{% /collapse %}}
{{%collapse "Prise en charge de l'asthme" "show" %}}

{{< mermaid title="Prise en charge de l'asthme par le médecin généraliste. Dr JB Fron d'après GINA 2023, ERS, SPLF 2021 et HAS" >}}
graph TB
  Asthme["<b>Asthme</b>"] --> stable("<b>État stable</b><br>—<br>- Maîtrise de l'asthme: ACT<br>- Auto-surveillance DEP<br>- Examen respiratoire<br>- Éducation thérapeutique<br>- Vérifier Plan d'action<br>- Traitement de fond pris<br>- Observance<br>- Comorbidités: atopique,<br>RGO, obésité, dépression<br>- EFR annuelle<br>± PAI") --> fond("<b>Traitement de fond</b><br>—<br>Paliers 2-3 mois:<br>- Adapter selon maîtrise,<br>traitement selon Niveau GINA") -. "Non contrôlé" .-> pneumologue("- Pneumologue<br>- Ameli Sophia Asthme<br>- École de l'Asthme<br>± ALD 14")
  Asthme --> exacerbation("<b>Exacerbation</b><br>—<br>Majoration des symptômes ≥ 48h<br>Sévère = corticoïdes oraux<br>ou Urgences") --> gravité("<b>Signes de gravité ?</b><br>—<br>- FC &gt; 110/min, bradycardie<br>- FR ≥ 25/min ou pauses<br>- Impossibilité de terminer<br>une phrase<br>- SpO2 &lt; 92%<br>- DEP ≤ 50%<br>- Hypotension<br>- Silence auscultatoire<br>- Cyanose<br>- Confusion, coma<br>- Épuisement") -- Non --> ambulatoire("<b>Traitement ambulatoire</b><br>—<br>- BACA à volonté<br>avec chambre d'inhalation ++<br>- Quadrupler le CSI<br>- Adulte: prednisone 40-50 mg/j 5-7j<br>- Enfant: 1-2 mg/kg/j (max 40)<br>3-5j<br>- Consultations de surveillance") -. Aggravation .-> gravité
    gravité -- Oui --> urgences("Appel du SAMU")
  style Asthme stroke:#4150f5, stroke-width:1px
{{< /mermaid >}}

> **CSI =** corticostéroïde inhalé (ou corticoïde inhalé) ; **CSO =** corticostéroïde oral (ou corticoïde oral)

{{% /collapse %}}
{{%sources%}}

{{< youtube id="kVODyHcz2xk" title="Mesure du débit expiratoire de pointe - Peak flow (IFMK Brest)" >}}

{{< video poster="https://splf.fr/wp-content/uploads/2021/11/Webinaire-2021-12-06-1300-500.jpg" mp4="https://dts.podtrac.com/redirect.mp4/docs.splf.fr/videos/Webinaires/2021/Webinaire-asthme-2021-12-09.mp4" description="Mise à jour des recommandations 2021 pour la prise en charge des patients asthmatiques adultes (SPLF)" >}}

- [Hequet R, et al. PED-ASTHMACORT : évaluation de l'exposition et de la pertinence de la prescription des corticoïdes généraux chez des enfants asthmatiques - étude observationnelle, prospective, monocentrique. Perfectionnement en Pédiatrie. 2026.](https://www.sciencedirect.com/science/article/abs/pii/S2588932X26001890)
- [Drummond D, et al. Recommandations de la SP2A (Société pédiatrique de pneumologie et d'allergologie) pour la prise en charge de l'asthme de l'enfant de 6 à 12 ans - Prise en charge thérapeutique et adaptation du traitement de fond. Rev Mal Respir. 2024.](https://www.sciencedirect.com/science/article/pii/S0761842524002444)
- [GINA. Global strategy for the asthma management and prevention. 2024.](https://ginasthma.org/archived-reports/)
- [Collège des Enseignants de Pneumologie (CEP). Hypersensibilité et allergies respiratoires chez l'adulte. Asthme, rhinite. Item 188. 2023.](https://cep.splf.fr/8eme-edition-du-referentiel-du-college-des-enseignants-de-pneumologie-cep-pour-la-preparation-des-epreuves-dematerialisees-nationales-edn/)
- Prescrire Redaction. Asthme. Premiers Choix Prescrire. Rev Prescrire. 2023.
- [Gaillard EA, et al. European Respiratory Society clinical practice guidelines for the diagnosis of asthma in children aged 5-16 years. Eur Respir J. 2021.](https://erj.ersjournals.com/content/58/5/2004173)
- [Collège de la Médecine Générale (CMG). Asthme de l'adulte et de l'enfant de plus de 12 ans : prévenir les exacerbations. 2021. (PDF)](https://cmg.fr/wp-content/uploads/2021/05/Asthme-de-ladulte-et-de-lenfant-2021.pdf)
- [Raherison-Semjen C, et al. Asthme. Revue des Maladies Respiratoires Actualités. 2020.](https://www.sciencedirect.com/science/article/abs/pii/S1877120320300598)
- [Santé Publique France. Asthme. 05/10/2020.](https://www.santepubliquefrance.fr/maladies-et-traumatismes/maladies-et-infections-respiratoires/asthme)
- [Raherison C, et al. Updated guidelines (2015) for management and monitoring of adult and adolescent asthmatic patients (from 12 years and older) of the Société de pneumologie de langue française (SPLF) (summary). Revue des Maladies Respiratoires. 2016. (PDF)](https://splf.fr/wp-content/uploads/2016/11/reco-asthme-re%CC%81sume%CC%81-2016.pdf)
- [HAS. Insuffisance respiratoire chronique grave secondaire à un asthme. 2006.](https://www.has-sante.fr/jcms/c_452137/fr/ald-n14-insuffisance-respiratoire-chronique-grave-secondaire-a-un-asthme)
- [HAS. Recommandations pour le suivi médical des patients asthmatiques adultes et adolescents. Recommandations de bonne pratique. 2004.](https://www.has-sante.fr/jcms/c_272363/fr/recommandations-pour-le-suivi-medical-des-patients-asthmatiques-adultes-et-adolescents)
- [SPLF. Plans d'action de l'asthme](https://splf.fr/plans-daction-dans-lasthme/)
- {{< references/aderim >}}

### Bibliographie en attente

- [Rivière S, Petat H. Crise d'asthme chez l'enfant de 6 à 12 ans. Pas à Pas en Pédiatrie. 2025.](https://pap-pediatrie.fr/pap-detail/mlf9)
- [Papi A, et al. European Respiratory Society Short Guidelines for the use of as-needed ICS/formoterol in mild Asthma. European Respiratory Journal. 2023.](https://erj.ersjournals.com/content/early/2023/08/31/13993003.00047-2023)
- [Société canadienne de pédiatrie. La prise en charge de l'asthme léger et très léger chez les enfants d'âge préscolaire, les enfants et les adolescents. Point de pratique. 2023.](https://cps.ca/fr/documents/position/asthme-leger)
- [Louis R, et al. European Respiratory Society Guidelines for the Diagnosis of Asthma in Adults. European Respiratory Journal. 2022.](https://erj.ersjournals.com/content/early/2022/02/03/13993003.01585-2021)
- [Inserm. Asthme : Portraits-robots des personnes à risque. 10/10/2022.](https://www.inserm.fr/actualite/asthme-portraits-robots-des-personnes-a-risque/)
- [Raherison-Semjen C, et al. Mise à jour des recommandations (2021) pour la prise en charge et le suivi des patients asthmatiques adultes sous l'égide de la Société de pneumologie de langue française (SPLF) et de la Société pédiatrique de pneumologie et allergologie (SP2A). Version longue. Revue des Maladies Respiratoires. 2021. (PDF)](https://splf.fr/wp-content/uploads/2021/12/recos-asthme-adultes-2021-version-longue.pdf)
- [Collège National des Pédiatres Universitaires (CNPU), Collège National Hospitalier et Universitaire de Chirurgie Pédiatrique (CNHUCP). Asthme. Pédiatrie Réussir son DFASM. 2021.](https://www.pedia-univ.fr/deuxieme-cycle/referentiel/pneumologie-cardiologie/asthme)
- [Marguet C; Groupe de Recherche Sur Les Avancées En PneumoPédiatrie. Prise en charge de la crise d'asthme de l'enfant (nourrisson inclus). Recommandations pour la pratique clinique [Management of acute asthma in infants and children: recommendations from the French Pediatric Society of Pneumology and Allergy]. Rev Mal Respir. 2007.](https://www.sciencedirect.com/science/article/abs/pii/S0761842507915673) (payant)
- [Société Française de Pédiatrie. Asthme.](https://www.sfpediatrie.com/ressources/pathologies/asthme-du-nourrisson)
- [SP2A](https://www.sp2a.fr/spa_documentation/asthme/)
- [Reconnaissance possible en Maladie professionnelle dans le cadre du Tableau 10 BIS](https://www.inrs.fr/publications/bdd/mp/tableau.html?refINRS=RG%2010%20BIS)

{{%/sources%}}
{{% modal title="Asthme intermittent de l'enfant" id="modal-asthme-intermittent-enfant"%}}

{{< clinique/asthme-intermittent-enfant >}}

{{% /modal %}}
{{% modal title="Bêta2-agonistes de courte durée d'action" id="modal-ttt-baca"%}}

{{< traitements/baca >}}

{{% /modal %}}
{{% modal title="Corticostéroïdes inhalés" id="modal-ttt-csi"%}}

{{< traitements/csi >}}

{{% /modal %}}
{{% modal title="LABA + CSI inhalés" id="modal-ttt-laba-csi"%}}

{{< traitements/laba-csi >}}

{{% /modal %}}
{{% modal title="LAMA inhalés" id="modal-ttt-lama"%}}

{{< traitements/lama >}}

{{% /modal %}}
{{% modal title="Asthma Control Test" id="modal-score-act"%}}

{{< scores/asthma-control-test >}}

{{% /modal %}}
{{% modal title="Childhood Asthma Control Test" id="modal-score-cact"%}}

{{< scores/childhood-asthma-control-test >}}

{{% /modal %}}
{{% modal title="Observance des traitements" id="modal-observance"%}}

{{< scores/observance >}}

{{% /modal %}}
{{% modal title="Vaccination anti-pneumococcique" id="modal-vaccin-pneumocoque"%}}

{{< traitements/vaccin-pneumocoque >}}

{{% /modal %}}
