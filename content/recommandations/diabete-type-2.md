+++
id = "0190e8c0-2937-7e87-8afb-52fec79d424b"
title = "Diabète de type 2 (DT2)"
titleSeo = "Diabète type 2 DT2"
prefix = "le "
longHtml = true
description = "Recommandations pour la prise en charge et le traitement du diabète type 2. Critères diagnostiques, rémission, dépistage des complications, metformine, GLP1 ..."
synonyms = []
auteurs = ["Jean-Baptiste FRON"]
date = "2020-04-27T17:23:12+02:00"
publishdate = "2020-04-27"
lastmod = "2026-08-14"
specialites = ["endocrinologie"]
annees = "2025"
sources = ["SFD", "HAS", "ESC", "ESH", "ADA", "EASD", "KDIGO"]
tags = ["B12", "diabète", "épreuve effort", "HTA", "insuline", "rétinopathie", "néphropathie", "risque cardiovasculaire", "neuropathie", "obésité", "SAS", "vaccin"]
english = ["Diabetes mellitus type 2"]
sctid = "44054006"
icd10 = ["E11", "E11.9", "E14", "O24.1"]
image = true
imageSrc = "Illustration du diabète par vectorjuice / Freepik"
rank = "false"
writing = "false"
todo = "En cas de grossesse: les objectifs glycémiques sont identiques au diabète gestationnel | summary suivi; metformine début de grossesse et réintroduire allaitement; Deuxième ligne préférer SGLT2 retirer bordure bleue, Shingrix, projet de gs AVANT;  renommer SOMP; KDIGO vitB12 que MRC?, Ajouter algo Haut risque; permis conduire, urgences hypergly HAS25p60; fragilité HAS25p65; alimentation HAS25p26; dysautonomie HAS25p44; pied HAS25p47 | maisons sport-santé, WATCH-DM ESC2023 src480; https://assurance-maladie.ameli.fr/sites/default/files/2020-09-22-cp-signature-avenant-4-pedicures-podologues.pdf | Post-IDM + diabète: simva + ézétimibe, https://professional.diabetes.org/meetings/mental-health-toolkit, indications fructosamine, https://www.ameli.fr/sites/default/files/Documents/Memo-diabete-complication-podologue.PDF | https://diabetesjournals.org/care/issue/47/Supplement_1"
+++

{{%article-summary%}}

Ce chapitre intègre les dernières recommandations SFD, HAS, ADA, ESC et ADA/EASD pour la prise en charge du diabète du type 2.

- Dépister tous 3 ans le diabète en cas de facteurs de risque (1-2 ans en cas de facteurs multiples):
  - facteur de risque cardiovasculaire
  - +45 ans avec: surpoids/obésité, origines non caucasiennes, antécédent personnel de diabète gestationnel ou de macrosomie, antécédent familial de diabète au 1^er^ degré, traitement à risque (antipsychotique, corticoïde, VIH ...), hypertension artérielle, HDL bas ≤ 0,35 g/L ou triglycérides ≥ 2 g/L, précarité sociale
  - Prédiabète (dépistage annuel), acanthosis nigricans
- Pour chaque personne vivant avec un diabète: changement du mode de vie, définir le {{< modal-btn modal-rcv >}}risque cardiovasculaire{{< /modal-btn >}}, sevrage tabagique obligatoire et prise en charge des points vitaux obligatoires (voir plus bas)
- {{< modal-btn modal-hba1c >}}Cible personnalisée d'hémoglobine glyquée{{< /modal-btn >}} (globalement 7 %) ({{< modal-btn modal-hba1c-faussee >}}situations où l'HbA1c n'est pas fiable{{< /modal-btn >}})
- Traitements du diabète: {{< modal-btn modal-metformine >}}metformine{{< /modal-btn >}}, {{< modal-btn modal-isglt2 >}}iSGLT2{{< /modal-btn >}} (oral, moins cher), {{< modal-btn modal-glp1 >}}AR GLP-1{{< /modal-btn >}} (± GIP) voire {{< modal-btn modal-idpp4 >}}iDPP4{{< /modal-btn >}}, {{< modal-btn modal-su >}}sulfamides{{< /modal-btn >}}, {{< modal-btn modal-insuline >}}insuline{{< /modal-btn >}} rarement, vaccinations
- [Dépistage des complications du diabète](#dépistage-des-complications-du-diabète) et des comorbidités
- Éducation thérapeutique du patient diabétique

Articles liés: [diabète type 1]({{% relref "diabete-type-1.md" %}}), [diabète gestationnel]({{% relref "diabete-gestationnel.md" %}}), [hypoglycémie chez le diabétique]({{% relref "hypoglycemie-diabetique.md" %}})

{{%/article-summary%}}
{{%collapse "Définitions"%}}

Diabète
: Hyperglycémie chronique dont le diagnostic est biologique:
    - 2 glycémies à jeun ≥ 1,26 g/L (jeûne nocturne de 10-12 heures, dans le mois)
    - ou HGPO-75g H2 ≥ 2 g/L
    - ou HbA1c ≥ 6,5 % (48 mmol/mol, non reconnue et non remboursée en France)
    - Glycémie ≥ 2 g/L (11,1 mmol/L) et symptômes (polyurie, polydipsie, amaigrissement)
: Au cours du diabète, l'atteinte coronaire est plus étendue, sévère et diffuse. 6 à 35 % ont une **[ischémie myocardique sans angor]({{% relref "syndrome-coronarien-chronique.md" %}})** et 50 % des [infarctus du myocarde]({{% relref "syndrome-coronarien-aigu.md" %}}) sont **silencieux** (*SFD 2021 CAD*). Le responsable majeur est le **LDL cholestérol**. Le risque d'[insuffisance cardiaque]({{% relref "insuffisance-cardiaque-chronique.md" %}}) est multiplié par 2 à 4.  
Les femmes avec DT2 sont à risque élevé d'[AVC]({{% relref "accident-vasculaire-cerebral.md" %}}).
: Épidémiologie du diabète en France: 3,5 millions de sujets traités, 80 % en surpoids ou obèses, 3/4 hypertendus, 13 % sont fumeurs et seulement 64 % reçoivent une statine (*Entred3*).

Hyperglycémie modérée à jeun (HGMAJ)
: Ou *prédiabète*, correspond au stade précurseur du diabète.
: La définition *ADA 2021* du prédiabète est biologique: HbA~1c~ 5,7 - 6,4 % (*OMS* est 6 - 6,4) ou glycémie à jeun 1 - 1,25 g/L (*OMS* est 1,1 - 1,25) ou HGPO-75g H2 1,4 - 1,99 g/L. En cas de valeur limite haute, répéter le dépistage à 3-6 mois.
: Le prédiabète doit faire contrôler la glycémie tous les ans.
: La perte d'un kg réduit de 43 % le risque de DT2 (*ESC 2019 diabetes*).

Rémission du diabète
: Définitions *EASD 2021*:
    - Diabète sous régime seul depuis ≥ 3 mois avec HbA~1c~ < 6,5 % (48 mmol/mol)
    - HbA~1c~ < 6,5 % à au moins 3 mois de la chirurgie bariatrique et de l'arrêt de tout traitement
    - HbA~1c~ < 6,5 % à au moins 6 mois du changement de mode de vie et au moins 3 mois de l'arrêt de tout traitement
: Lorsque la {{< modal-btn modal-hba1c-faussee >}}mesure de l'HbA1c n'est pas fiable{{< /modal-btn >}}, recours à la glycémie à jeun < 1,26 g/L ou estimation par automesure (la glycémie moyenne doit être < 6,5 % d'équivalent HbA1c).
: Le *dépistage des complications* du diabète doit être poursuivi, avec la surveillance de l'HbA~1c~ tous les 3 à 12 mois.

### Conversion des unités du diabète

{{< outils/hba1c-conversion >}}

### Abréviations

ADA
: {{%lang%}}American Diabetes Association{{%/lang%}}

DT2
: diabète type 2

ESC
: {{%lang%}}European Society of Cardiology{{%/lang%}}

ETP
: éducation thérapeutique du patient

HAS
: Haute Autorité de Santé

HGPO
: Hyperglycémie provoquée par voie orale

MTMV
: modification thérapeutique du mode de vie

SFD
: Société Francophone du Diabète
{.dl-inline}

{{% /collapse %}}
{{%collapse "Les points vitaux du diabète type 2" %}}

> [!WARNING]
> Une personne avec un diabète type 2 est souvent à {{< modal-btn modal-rcv >}}haut voire très haut risque cardiovasculaire{{< /modal-btn >}} {{%class%}}(risque CV x2-4){{%/class%}}.

- Suivi tous les 3-6 mois
- HbA~1c~ cible: {{< modal-btn modal-hba1c >}}globalement **7%**{{< /modal-btn >}} (SFD, ESC 2023)
- [Arrêt du tabac]({{% relref "arret-tabac.md" %}}) (dont passif et électronique) et alcool (à moindre risque)
- [Hypertension artérielle]({{% relref "hypertension-arterielle.md" %}})
  - Seuil diagnostique de la maladie cardiovasculaire: ≥ 130/80 mmHg (prévention primaire avant 60 ans: si {{< scores/score2-diabetes >}} ≥ 10 % -- *ESC 2024*)
  - Cible générale: **120**-129 / **70**-79 mmHg (*ESC 2024*)
  - Bithérapie faible dose (après échec des RHD pendant 3 mois si PA élevée): {{%modal-btn "modal-iec"%}}IEC + TZD/ICa{{%/modal-btn%}} ou {{%modal-btn "modal-ara2"%}}ARA2 + TZD/ICa{{%/modal-btn%}}, titration mensuelle  
  {{%class%}}Considérer si albuminurie sans hypertension.{{%/class%}}
- Définir le {{< modal-btn modal-rcv >}}risque cardiovasculaire{{< /modal-btn >}} (avec le {{< scores/score2-diabetes >}} en prévention primaire chez le 40-69 ans) ...
- Afin de déterminer le LDL cible (souvent < 0,7 g/L) par {{< modal-btn modal-statine-intensite >}}statine de haute intensité{{< /modal-btn >}} (± ézétimibe)
- Activité physique adaptée
  - Lutte contre la sédentarité: bouger 1-5 minutes chaque heure
  - **Prescrire** une activité physique adaptée d'endurance et de renforcement musculaire pendant 3 mois, renouvelable, à raison de 2 à 3 séances par semaine ([ONAPS](https://onaps.fr/boite-a-outils/sensibiliser/))
  - **Au moins 150 minutes** (2h30) d'activité physique modérée par semaine (75 si intense). Renforcement musculaire 3 j/sem.  
    Commencer par 10 min de marche/j, danse de salon, jardinage ou autre objectif *SMART*. [Guide patient HAS APA](https://www.has-sante.fr/jcms/p_3391317/fr/l-activite-physique-pour-votre-sante-diabete-de-type-2)
  - Enfant/adolescent: ≥ 1 h/j (modérée à intense) et renforcement musculaire/squelette 3 j/sem
  - Avec l'âge, favoriser la souplesse 2 à 3 jours par semaine (yoga, Thai-chi)
- Surpoids  
  Suivi poids et  trimestriel, perte de poids (5-15 %), {{< modal-btn modal-glp1 >}}AR GLP-1{{< /modal-btn >}} (± GIP) voire [chirurgie bariatrique]({{% relref "obesite-adulte.mdn" %}}).
- Alimentation avec 3 repas équilibrée, {{< modal-btn modal-regime >}}régime méditerranéen{{< /modal-btn >}}
- Vaccinations  
  [Covid-19]({{% relref "covid-19.md" %}}) et [grippe]({{% relref "grippe.md" %}}) annuels, {{< modal-btn modal-vaccin-pneumocoque >}}pneumocoque{{< /modal-btn >}}, zona (Shingrix).
- Dépistages recommandés
  - Dépister anxiété et [dépression]({{% relref "depression.md" %}}): {{< modal-btn modal-phq4 >}}questionnaire PHQ-4{{< /modal-btn >}}
  - {{< modal-btn modal-saos-diabete >}}Apnées du sommeil{{< /modal-btn >}} {{%class%}}(65-85 %){{%/class%}}
  - [Dysfonction érectile]({{% relref "dysfonction-erectile.md" %}}) (50 %) ou de la femme (IFSF)
  - Insuffisance cardiaque ([questionnaire EPOF](https://www.vaincrelinsuffisancecardiaque.org/wp-content/uploads/2023/04/IC-EPOF-BNP-1.pdf))
  - Dépistage organisé des [cancers](/tags/cancer/)
- Symptômes  
  Hypoglycémies, polyuro-polydipsie, angor, claudication, dyspnée, AIT, troubles visuels ou sensitifs, digestifs.
- Indications au suivi endocrinologique:
  - Grossesse ou projet de grossesse
  - HbA1c initiale > 9 %
  - Diabète avec complication micro ou macrovasculaire
  - Survenue avant 40 ans, avant 30 ans sur 3 générations
  - IMC normal, AEG, amaigrissement, hyperglycémie inaugurale majeure, obésité grade 3
  - Échec des premières lignes de traitement, insulinothérapie poly-injections, [hypoglycémies]({{% relref "hypoglycemie-diabetique.md" %}}), souhait du praticien
- Si maladie rénale chronique: {{< modal-btn modal-isglt2 >}}iSGLT2{{< /modal-btn >}} systématique  
  {{%class%}}et finérénone (Kerendia® en [AAC](https://ansm.sante.fr/tableau-acces-derogatoire/kerendia)){{%/class%}}
- Soutien psychologique
- Association de patients: [programme d'accueil de la Fédération Française des Diabétiques](https://www.federationdesdiabetiques.org/je-m-inscris-a-la-newsletter-kitb), [Union sport et diabète](https://www.unionsportsetdiabete.com/) ...
- Déclarer l'[ALD n°8]({{% relref "affection-longue-duree.md" %}}) et proposer le service de suivi **Sophia** (inscription sur *Amelipro*)

> [!INFO]
> Le contrôle glycémique, tensionnel et lipidique réduit la survenue d'événements cardiovasculaires de 75%. -- *ESC 2019 diabetes*

{{% /collapse %}}
{{%collapse "Escalade thérapeutique du diabète" "show" %}}

### Aide au choix du traitement antidiabétique d'après SFD 2025 et HAS 2024

- {{< modal-btn modal-hba1c >}}Cible d'HbA1c personnalisée{{< /modal-btn >}}
- Cliquer sur la classe thérapeutique pour afficher plus d'informations sur la prise en charge  
  Les classes préférentielles ont une <span class="border border-primary p-1">bordure bleue</span>.
- **Objectif 0 [hypoglycémie]({{% relref "hypoglycemie-diabetique.md" %}}) !**
- Réévaluation de l'efficacité et de la tolérance **3-6 mois** après chaque modification
- En cas de grossesse: les objectifs glycémiques sont identiques au [diabète gestationnel]({{% relref "diabete-gestationnel.md" %}})

<div class="card-util">
<div class="bg-primary-light rounded-lg p-4 my-4">
  <div class="m-0">
    <p class="typography-headline-5">Comorbidités</p>
    <input type="radio" name="assistant" id="standard" class="d-input-none" checked>
    <label for="standard" class="chip chip-action chip-choice">Sans</label>
    <input type="radio" name="assistant" id="obese" class="d-input-none">
    <label for="obese" class="chip chip-action chip-choice" data-toggle="tooltip" title="Obésité, maladie hépatique">Obésité / MASLD</label>
    <input type="radio" name="assistant" id="mcv" class="d-input-none">
    <label for="mcv" class="chip chip-action chip-choice" data-toggle="tooltip" title="Maladie cardiovasculaire">Cardiovasculaire</label>
    <input type="radio" name="assistant" id="mrc" class="d-input-none">
    <label for="mrc" class="chip chip-action chip-choice" data-toggle="tooltip" title="Maladie rénale chronique">MRC</label>
    <input type="radio" name="assistant" id="ic" class="d-input-none">
    <label for="ic" class="chip chip-action chip-choice" data-toggle="tooltip" title="Insuffisance cardiaque">Insuf. cardiaque</label>
    <input type="radio" name="assistant" id="age" class="d-input-none">
    <label for="age" class="chip chip-action chip-choice" data-toggle="tooltip" title="+75 ans fragile">+75 ans fragile</label>
    <input type="radio" name="assistant" id="dependant" class="d-input-none">
    <label for="dependant" class="chip chip-action chip-choice" data-toggle="tooltip" title="+75 ans dépendant">+75 ans dépendant</label>
  </div>
</div>

Toujours
{.typography-overline}

Changement des habitudes alimentaires, lutte contre la sédentarité et activité physique adaptée.

Réévaluation à 3-6 mois.

**Suivi spécialisé** néphrologique (< 45 mL/min ou déclin rapide) et diabétologique.
{.choix-mrc}

**Chirurgie bariatrique indiquée à partir de 35 d'IMC**, ou 30 au cas par cas (nutritionniste).
{.choix-obese}

---

### Première ligne {.text-primary .typography-overline}

Évaluation gériatrique et éviter un régime restrictif
{.font-weight-bold .choix-age}

<button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-metformine">Metformine</button>
<button class="chip chip-action choix-mrc choix-ic choix-mcv" type="button" data-toggle="modal" data-target="#modal-isglt2">+ iSGLT2</button>
<button class="chip chip-action choix-mcv" type="button" data-toggle="modal" data-target="#modal-glp1">ou AR GLP-1</button>
<button class="chip chip-action choix-obese" type="button" data-toggle="modal" data-target="#modal-glp1">± AR GLP-1 (± GIP)</button>

Suspendre la metformine en cas de décompensation.
{.my-2 .choix-ic}

**La metformine doit être maintenue au long cours** <span class="font-weight-normal choix-mrc">(suspendue sous 30 mL/min).</span>.
<!-- 2e intention -->

---

Deuxième ligne - Ajouter au choix
{.text-primary .typography-overline .mt-4 .choix-standard .choix-obese}

<span class="choix-standard choix-obese choix-mcv">Possibilité de proposer d'emblée une bithérapie si déséquilibre initial important (HbA<sub>1c</sub> ≥ 8,5 %).</span> Avis endocrinologique souhaitable si HbA<sub>1c</sub> ≥ 10 %.

<div class="mb-2 choix-standard">
  <button class="chip chip-action border border-primary" type="button" data-toggle="modal" data-target="#modal-isglt2">iSGLT2</button> ou 
  <button class="chip chip-action border border-primary" type="button" data-toggle="modal" data-target="#modal-glp1">AR GLP-1 (± GIP)</button>
  
  <p class="my-3">Moins bénéfiques:<button class="chip chip-action border" type="button" data-toggle="modal" data-target="#modal-idpp4">iDPP4</button>, préférable à un <button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-su">SU</button>.</p>

> **NB.** iSGLT2 ou AR GLP-1 d'emblée en cas de risque cardiovasculaire élevé en prévention primaire.
{.choix-standard}

</div>
<div class="mb-2 choix-obese">
  <button class="chip chip-action flex-grow-1 border border-primary" type="button" data-toggle="modal" data-target="#modal-glp1">AR GLP-1</button>
  <button class="chip chip-action flex-grow-1" type="button" data-toggle="modal" data-target="#modal-isglt2">iSGLT2</button>
  <p class="text-primary typography-overline mt-3">Troisième ligne</p>
  <button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-glp1">AR GLP-1</button> + <button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-isglt2">iSGLT2</button>
  <p class="mt-2">Si insuffisants: avis endocrinologique et informer sur la chirurgie bariatrique.</p>
</div>
<div class="mb-2 choix-mrc choix-mcv choix-ic">

---

Deuxième ligne
{.text-primary .typography-overline .mt-3}

<button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-isglt2">iSGLT2</button> + <button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-glp1">AR GLP-1 (± GIP)</button>

Suivi spécialisé endocrinologique.
{.mt-3}

Un **capteur de glycémie** est préconisé en cas de SU, glinide ou insuline et de MRC avancée (mais remboursé uniquement avec l'insuline).
{.choix-mrc}

Maintenir les traitements en cas d'introduction d'insuline.
{.choix-mrc}

</div>
<div class="mb-2 choix-mcv choix-ic choix-mrc">

---

Troisième ligne
{.text-primary .typography-overline .mt-3}

<button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-isglt2">iSGLT2</button> + <button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-glp1">AR GLP-1 (± GIP)</button> + <button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-insuline">Insuline basale</button>
</div>
<div class="mb-2 choix-age">

---

Deuxième ligne
{.text-primary .typography-overline}

<button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-idpp4">iDPP4</button>
<p>Si fragile avec MRC, MCV ou IC: <button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-idpp4">iDPP4</button> et/ou <button class="chip chip-action flex-grow-1" type="button" data-toggle="modal" data-target="#modal-isglt2">iSGLT2</button></p>

---

Troisième ligne
{.text-primary .typography-overline}

<button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-insuline">Insuline basale</button> <button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-idpp4">± iDPP4</button>
<p>Si fragile avec MRC, MCV ou IC: <button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-idpp4">± iDPP4</button> et/ou <button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-isglt2">iSGLT2</button></p>
</div>
<div class="mb-2 choix-dependant">

---

Deuxième ligne
{.text-primary .typography-overline}

<button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-idpp4">iDPP4</button>

---

Troisième ligne
{.text-primary .typography-overline}

<button class="chip chip-action" type="button" data-toggle="modal" data-target="#modal-insuline">Insuline basale</button>
</div>
<div class="mb-2 choix-standard">

---

Troisième ligne - Selon les traitements essayés
{.text-primary .typography-overline .mt-4}

<div class="accordion mb-5" id="accordionExample">
  <div class="card">
    <div class="card-header" id="headingThree" data-toggle="collapse" data-target="#collapseThree" aria-expanded="false" aria-controls="collapseThree" role="button">
      <h4 class="card-title">Après iSGLT2</h4>
    </div>
    <div id="collapseThree" class="collapse" data-parent="#accordionExample">
      <div>
        <ul class="list-group list-group-flush">
          <li class="list-group-item list-group-item-action lgi-choice" data-toggle="modal" data-target="#modal-glp1">Ajouter ou substituer par un AR GLP-1</li>
          <li class="list-group-item list-group-item-action lgi-choice" data-toggle="modal" data-target="#modal-idpp4">Ajouter un iDPP4</li>
          <li class="list-group-item list-group-item-action" data-toggle="modal" data-target="#modal-su">Ajouter un SU</li>
          <li class="list-group-item list-group-item-action" data-toggle="modal" data-target="#modal-insuline">Substituer par une insuline basale</li>
        </ul>
      </div>
    </div>
  </div>
  <div class="card">
    <div class="card-header" id="headingOne" data-toggle="collapse" data-target="#collapseOne" aria-expanded="false" aria-controls="collapseOne" role="button">
      <h4 class="card-title">Après iDPP4</h4>
    </div>
    <div id="collapseOne" class="collapse" data-parent="#accordionExample">
      <div>
        <ul class="list-group list-group-flush">
          <li class="list-group-item list-group-item-action lgi-choice" data-toggle="modal" data-target="#modal-glp1">Substituer par un AR GLP-1</li>
          <li class="list-group-item list-group-item-action lgi-choice" data-toggle="modal" data-target="#modal-isglt2">Ajouter un iSGLT2</li>
          <li class="list-group-item list-group-item-action" data-toggle="modal" data-target="#modal-su">Ajouter un SU</li>
          <li class="list-group-item">Ajouter un glinide</li>
          <li class="list-group-item list-group-item-action" data-toggle="modal" data-target="#modal-insuline">Substituer par une insuline basale</li>
        </ul>
      </div>
    </div>
  </div>
  <div class="card">
    <div class="card-header" id="headingFour" data-toggle="collapse" data-target="#collapseFour" aria-expanded="false" aria-controls="collapseFour" role="button">
      <h4 class="card-title">Après AR GLP-1</h4>
    </div>
    <div id="collapseFour" class="collapse" data-parent="#accordionExample">
      <div>
        <ul class="list-group list-group-flush">
          <li class="list-group-item list-group-item-action lgi-choice" data-toggle="modal" data-target="#modal-isglt2">Ajouter un iSGLT2</li>
          <li class="list-group-item list-group-item-action" data-toggle="modal" data-target="#modal-su">Ajouter un SU</li>
          <li class="list-group-item">Ajouter un glinide</li>
          <li class="list-group-item list-group-item-action" data-toggle="modal" data-target="#modal-insuline">Associer (voire substituer) à une insuline basale</li>
        </ul>
      </div>
    </div>
  </div>
  <div class="card">
    <div class="card-header" id="headingTwo" data-toggle="collapse" data-target="#collapseTwo" aria-expanded="false" aria-controls="collapseTwo" role="button">
      <h4 class="card-title">Après sulfamide</h4>
    </div>
    <div id="collapseTwo" class="collapse" data-parent="#accordionExample">
      <div>
         <ul class="list-group list-group-flush">
          <li class="list-group-item list-group-item-action lgi-choice" data-toggle="modal" data-target="#modal-glp1">Substituer par un AR GLP-1</li>
          <li class="list-group-item list-group-item-action lgi-choice" data-toggle="modal" data-target="#modal-isglt2">Ajouter un iSGLT2</li>
          <li class="list-group-item list-group-item-action lgi-choice" data-toggle="modal" data-target="#modal-idpp4">Ajouter un iDPP4</li>
          <li class="list-group-item list-group-item-action lgi-choice" data-toggle="modal" data-target="#modal-glp1">Réduire et ajouter un AR GLP-1</li>
          <li class="list-group-item list-group-item-action" data-toggle="modal" data-target="#modal-insuline">Substituer par une insuline basale</li>
        </ul>
      </div>
    </div>
  </div>
</div>
<!-- 4e intention -->

---

4e intention
{.text-primary .typography-overline .mt-3}

- Avis endocrinologique de préférence
- Metformine + <a role="button" data-toggle="modal" href="#modal-glp1">AR GLP-1</a>
- Voire metformine + <a role="button" data-toggle="modal" href="#modal-glp1">AR GLP-1</a> + <a role="button" data-toggle="modal" href="#modal-isglt2">iSGLT2</a>
- ou metformine + <a role="button" data-toggle="modal" href="#modal-insuline">insuline basale</a> ± AR GLP/1/SGLT2

</div>
</div>
<script>
window.addEventListener('load', () => {
  $(function () {
    const allElems = $('[class*="choix-"]')
    $('[class*="choix-"]:not(.choix-standard)').addClass('d-input-none')
    $(':radio').on('change', function() {
      if ( $(':radio:checked').length === 0 ) {
        allElems.addClass('d-input-none')
        $(`.choix-standard`).removeClass('d-input-none')
      }
      else if ($(this).is(':checked')) {
        allElems.addClass('d-input-none')
        $(`.choix-${this.id}`).removeClass('d-input-none')
      }
    });
  });
})
</script>

{{% /collapse %}}
{{%collapse "Dépistage des complications du diabète" %}}

### Bilan biologique annuel du diabétique

{{%info%}}

- HbA~1c~ (tous les 3-6 mois)
- Bilan lipidique (LDL, HDL, CT, TG) à jeun
- ASAT, ALAT, GGT, PAL, TP, plaquettes {{< modal-btn modal-fib4 >}}score FIB-4{{< /modal-btn >}}
- Créatininémie et DFG {{< modal-btn modal-ckd-epi >}}CKD-EPI{{< /modal-btn >}}
- Ratio albuminurie/créatininurie (RAC) sur échantillon
- Si HTA: ionogramme sanguin
- Si obésité, HTA, dyslipidémie, maladie rénale, coronaropathie, femme ou bas socio-éco: (NT-pro)BNP
{{%/info%}}

Autres examens **annuels** de suivi: **ECG**, **fond d'œil** (tous les 2 ans si bien contrôlé).

### Les complications et comorbidités du diabète à dépister

| Appareil     | Soins                                                                                            | Source                   |
| ------------ | ------------------------------------------------------------------------------------------------ | ------------------------ |
| [AAA]({{% relref "anevrysme-aorte-abdominale.md" %}}) | Échographie si homme 65-75 ans et tabac ou ATCD familial AAA 1^er^ degré, AOMI | ACC/AHA 2022 |
| AINS         | Éviter toute prise                                                                               | Communiqué ESC 2022      |
| [Apnées du sommeil]({{% relref "syndrome-apnees-obstructives-sommeil.md" %}}) | {{< modal-btn modal-saos-diabete >}}Dépistage annuel{{< /modal-btn >}} | HAS 2025 |
| AOD (rivaroxaban) | Aspirine + AOD à considérer si coronaropathie stable ou AOMI/artériopathie et risque hémorragique faible | ADA 2023    |
| [AOMI]({{% relref "arteriopathie-obliterante-membres-inferieurs.md" %}}) | Symptômes + pouls + cutané et IPS annuels. IPS si ulcération | HAS 2025 |
| Aspirine prev primaire | 75-100 mg/j pourrait être considéré (sauf CI)<br>75-160 mg/j envisageable si {{< modal-btn modal-rcv >}}(très) haut risque CV{{< /modal-btn >}} ou {{< modal-btn modal-coronaire-diabete >}}coronaire{{< /modal-btn >}} sans risque de saignement | ESC 2023<br>ADA 2023, ESC 2021 |
| Aspirine prev secondaire | 75-100 mg/j si coronarien ou revascularisation<br>75-160 mg/j ± associé selon la pathologie, prolonger bi-antiagrégants si bien toléré (max 3 ans) | ESC 2023 diabetes<br>ADA 2023, ESC 2019 diabetes |
| ==[Automesure tensionnelle]({{% relref "automesure-tensionnelle.md" %}})== | Trimestrielle, au mieux mensuelle si HTA | HAS 2025, ESC 2024 HTA |
| [AVC]({{% relref "accident-vasculaire-cerebral.md" %}}) | Femmes à haut risque: éducation, correction des FRCV  | ESC 2023 diabetes        |
| Boulimie et TCA | {{< modal-btn modal-scoff >}}Questionnaire SCOFF{{< /modal-btn >}} pour le dépistage          | HAS 2019                 |
| [Cancer du pancréas]({{% relref "cancer-pancreas.md" %}}) | Scanner AP injecté si:<br>- Diabète < 12 mois: ≥ 50 ans sans ATCD familial ni surpoids OU amaigrissement > 10%<br>- Pancréatite chronique + apparition ou décompensation de diabète | INCa 2019 |
| Cardiologue  | Si ECG anormal, symptômes, risque cardiovasculaire élevé/très élevé: suivi annuel                | HAS 2025                 |
| Chirurgie bariatrique | < 65 ans avec IMC ≥ 40 OU IMC ≥ 35 avec ≥ 1: HTA, apnées du sommeil ou autres, diabète type 2, ostéo-articulaires invalidantes, MASH OU IMC ≥ 30 en dernier recours | HAS 2022 et 2009 obésité |
| [Covid-19]({{% relref "covid-19.md" %}}) | Antiviral en urgence si infection Covid-19                           | HAS 2023                 |
| Dentaire     | Suivi annuel                                                                                     | HAS 2025                 |
| [Douleurs neuropathiques]({{% relref "douleur-neuropathique.md" %}}) | Chapitre dédié                           | SFETD 2021               |
| Dysautonomie | Dépistage annuel: hypotension orthostatique, tachycardie de repos, xérose cutanée, digestion. Aggravation par tricycliques | HAS 2025 |
| Dyslipidémie | Voir Risque cardiovasculaire (plus bas)                                                          |                          |
| [Dysfonction érectile]({{% relref "dysfonction-erectile.md" %}}) | Interrogatoire systématique. Si présente: dépistage annuel hypotension orthostatique, dysfonction vésicale | AIUS 2018 |
| ECG          | Annuel (VPN très faible)                                                                         | HAS 2025                 |
| [Épreuve d'effort]({{% relref "epreuve-effort.md" %}}) | [Angor]({{% relref "syndrome-coronarien-chronique.md" %}}), dyspnée inexpliquée, réduction des performances, {{< modal-btn modal-coronaire-diabete >}}très haut risque coronaire{{< /modal-btn >}} (/3-5 ans). Reprise effort intense | HAS 2024, ESC 2023, ADA 2023, SFD 2021 CAD |
| Fibrate      | Envisager si {{< modal-btn modal-coronaire-diabete >}}(très) haut risque coronaire{{< /modal-btn >}} avec LDL cible mais TG > 2 g/L et HDL bas | SFD 2021 CAD |
| [Fibrillation atriale]({{% relref "fibrillation-atriale.md" %}}) | Tout âge: dépistage opportuniste par pouls/ECG. +75 ans: ECG systématique à considérer | ESC 2023 diabetes |
| Gynécologie  | Suivi annuel                                                                                     | HAS 2025                 |
| [Hypertension artérielle]({{% relref "hypertension-arterielle.md" %}}) | Dépistage avec brassard adapté tous les 1 à 3 ans | ESH 2024      |
| [Incontinence urinaire]({{% relref "incontinence-urinaire-femme.md" %}}) | Dépistage à l'interrogatoire         | ANAES 2003               |
| [Insuffisance cardiaque]({{% relref "insuffisance-cardiaque-chronique.md" %}}) | Dépister avec le [questionnaire EPOF](https://www.vaincrelinsuffisancecardiaque.org/wp-content/uploads/2023/04/IC-EPOF-BNP-1.pdf) et (NT-pro)BNP si suspicion<br>(NT-pro)BNP annuel si: obésité, HTA, dyslipidémie, maladie rénale, coronaropathie, femme, bas socio-éco | ESC 2023 diabetes, SFC 2023<br>ADA 2022 |
| [Stéatopathie métabolique]({{% relref "steatose-hepatique-et-nash.md" %}}) | Dépistage par échographie abdominale | AFEF 2020              |
| [Stéatohépatite]({{% relref "steatose-hepatique-et-nash.md" %}}) (MASH) | {{< modal-btn modal-fib4 >}}Score FIB-4{{< /modal-btn >}} annuel | HAS 2025 |
| [Néphropathie]({{% relref "insuffisance-renale-chronique.md" %}}) | Créatininémie et ratio albuminurie/créatininurie (RAC) annuels | HAS 2025 |
| Neuropathie  | Dépistage annuel: ROT, diapason, podologue: {{< modal-btn modal-monofilament >}}monofilament{{< /modal-btn >}} et {{< modal-btn modal-grade-podologique >}}grade podologique{{< /modal-btn >}}, pic-touche, diapason, [hypotension orthostatique]({{% relref "hypotension-orthostatique.md" %}}), sécheresse cutanée | HAS 2025, ADA 2023 et ESC 2019 diabetes |
| Permis de conduire | Voir [permis de conduire]({{% relref "pathologies-permis-conduire.md" %}})                 | HAS 2025                 |
| Rétinopathie | Dépistage annuel. Tous les 2 ans si: pas d'insuline, équilibre tensionnel et glycémique optimaux. Grossesse: avant, trimestrielle puis post-partum. Post-cataracte: intensifiée durant 12 mois | HAS 2025 |
| Risque cardiovasculaire | En l'absence de {{< modal-btn modal-rcv >}}risque élevé{{< /modal-btn >}}, {{< scores/score2-diabetes >}} annuel en prévention primaire chez le 40-69 ans | HAS, ESC 2025 |
| Score calcique | Pas d'argument pour l'utiliser pour la classification du RCV<br>{{< modal-btn modal-coronaire-diabete >}}≥ 2 facteurs de haut risque coronaire{{< /modal-btn >}} ± test d'effort | ESC 2023 diabetes<br>SFD 2021 CAD |
| [SOPK]({{% relref "syndrome-ovaires-polykystiques-sopk.md" %}})/SOMP | Envisager le dépistage chez la femme          | ESHRE 2023               |
| Statine, LDL | Voir la section *Les points vitaux*                                                              |                          |
| [Syndrome de Cushing]({{% relref "syndrome-cushing.md" %}}) | Étayer si: syndrome plurimétabolique, diabète déséquilibré sans cause évidente, symptômes | PNDS Cushing 2022 |
| [Vitamine B12]({{% relref "carence-vitamine-b12.md" %}}) | Si metformine depuis +4 ans: dosage et surveillance régulière | KDIGO 2022 diabetes<br>ADA/EASD 2022 |
{caption="Rythme de dépistage des complications et comorbidités du diabète. Dr JB Fron d'après Sociétés Savantes mentionnées" class="table-wrap"}

> **AAA** = anévrysme de l'aorte abdominale ; **MRC** = maladie rénale chronique ; **aspirine:** IPP si risque élevé de saignement digestif ;  
Épreuve d'effort: évaluer les facteurs de risque: FRCV usuels, tour de taille, ancienneté du diabète, HbA~1c~, complications, dysfonction érectile, SAHOS, MASH

{{% /collapse %}}
{{%collapse "Appareillage" %}}

- 1 autopiqueur annuel
- Lecteur de glycémie  
  - 1 lecteur remboursé tous les 4 ans
  - **Indications à l'autosurveillance glycémique:** **insuline** envisagée ou en cours, insulinosécréteur (sulfamide, glinide), visée pédagogique lorsque la cible n'est pas atteinte, déséquilibre aigu (infection, corticoïdes, suspension du traitement), (désir de) **grossesse**, **comorbidité faussant l'HbA~1c~** (anémie, hémoglobinopathie, hémolyse, insuffisance rénale sévère, [cirrhose]({{% relref "cirrhose.md" %}})
  - Sous insuline (préférer un capteur): 2 à 4 contrôles quotidiens (insuline basale seule), 4 à 6 dans les autres cas. Globalement cible avant le repas 0,7 - 1,2 g/L, post-prandiale (H2) < 1,8 g/L
  - Insuline envisagée: 2-4/j
  - Insulinosécréteur: 2/semaine à 2/j
- **Capteur de glycémie**
  - Indication: insulinothérapie
  - [Freestyle Libre 2](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000043507006)) (26 capteurs/an remboursés) ou Libre 2 plus (24/an), [Freestyle Libre Select](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000051549307), [Dexcom One](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000047911730) ou One + (36/an)
- Stylo à insuline connecté (Novopen 6, Novopen Echo Plus)  
  1 stylo par an.
- Lecteur de cétonémie
  - Indication: multi-injections d'insuline avec iSGLT2 (10 électrodes/an -- HAS 2025, [Arrêté du 26 mars 2021](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000043294838))

> -- *[Ameli 2025](https://www.ameli.fr/medecin/exercice-liberal/memos/troubles-endocriniens/diabete/prise-en-charge-et-suivi-du-patient/suivi/auto-surveillance-glycemique-du-patient-diabetique-systeme-freestyle-libre)*

| Situation | Temps dans la cible<br>TIR<br>0,7-1,8 g/L | Temps en dessous<br>de la cible TBR<br>< 0,7 g/L | <br><br>< 0,54 g/L | Temps au dessus<br>de la cible TAR<br>> 1,8 g/L | <br><br>> 2,5 g/L |
| - | - | - | - | - | - |
| Cas général (hors grossesse) | > 70 % | < 4 % | < 1 % | < 25 % | < 5 % |
| Personne âge et/ou <br>[risque hypoglycémique]({{% relref "hypoglycemie-diabetique.md" %}})<br>sévère | > 50 % | < 1 % | 0 % | < 50 % | < 10 % |
{caption="Objectifs glycémiques avec un capteur de glucose interstitiel selon SFD 2025" class="table-wrap"}

{{% /collapse %}}
{{%sources%}}

{{< card-link-external title="e-learning EASD: Diabète" url="https://easd-elearning.eu/courses/management-of-hyperglycaemia-in-type-2-diabetes/">}}

{{< card-link-external title="Ameli Data Pathologies. Dépenses des soins liés au diabète" image="ameli" subtitle="Data ameli" url="https://data.ameli.fr/pages/pathologies/?refine.patho_niv1=Diab%C3%A8te">}}

{{< youtube id="jeOxsF9n__0" title="Webinaire Diabète de type 2 de l'adulte : quelles stratégies thérapeutiques ? (HAS)" >}}

{{< video poster="https://www.sfdiabete.org/files/files/Vidéo/2024/20240124_sfd_dt2_2024.png" mp4="https://www.sfdiabete.org/files/files/Vidéo/2024/20240124_sfd_dt2_2024.mp4" description="Prise de position de la SFD sur le traitement du DT2 : quoi de neuf en 2024 ? (Fréquence Médicale)" >}}

- [Référentiel de la Société francophone du diabète (SFD) : vaccination chez la personne vivant avec un diabète - 2025. Médecine des Maladies Métaboliques. 2026.](https://www.sciencedirect.com/science/article/abs/pii/S1957255725003657)
- {{< references/sfd-dt2-2025 >}}
- [HAS. Parcours de soins du patient adulte vivant avec un diabète de type 2. 2025.](https://www.has-sante.fr/jcms/p_3634754/fr/parcours-de-soins-du-patient-adulte-vivant-avec-un-diabete-de-type-2)
- {{< references/calendrier-vaccinal >}}
- [HAS. Stratégie thérapeutique du patient vivant avec un diabète de type 2. 2024.](https://www.has-sante.fr/jcms/p_3191108/fr/strategie-therapeutique-du-diabete-du-type-2-fiche-memo-et-parcours-de-soins-integres-note-de-cadrage)
- [McEvoy J, et al, ESC Scientific Document Group. 2024 ESC Guidelines for the management of elevated blood pressure and hypertension: Developed by the task force on the management of elevated blood pressure and hypertension of the European Society of Cardiology (ESC) and endorsed by the European Society of Endocrinology (ESE) and the European Stroke Organisation (ESO). European Heart Journal. 2024.](https://academic.oup.com/eurheartj/advance-article/doi/10.1093/eurheartj/ehae178/7741010)
- [HAS, ANRS. Traitement de la Covid-19. 22/12/2023.](https://www.has-sante.fr/jcms/p_3447571/fr/traitement-de-la-covid-19)
- [Diévart F et al. Quand et comment utiliser les inhibiteurs de la SGLT2 ou gliflozines en pratique clinique ? Nephrol Ther. 2023.](https://hal.science/hal-04541399)
- {{< references/esc-diabetes-2023 >}}
- {{< references/esh-2023 >}}
- [Holt A, et al. Heart Failure Following Anti-Inflammatory Medications in Patients With Type 2 Diabetes Mellitus. JACC. 2023.](https://www.jacc.org/doi/10.1016/j.jacc.2023.02.027)
- [Société Française de Cardiologie. Insuffisance cardiaque, mieux informer pour mieux la détecter. 2023.](https://www.sfcardio.fr/insuffisance-cardiaque-mieux-informer-pour-mieux-la-detecter/) (SFC)
- {{< references/ada-soc >}}
- [Davies MJ, et al. Management of hyperglycaemia in type 2 diabetes, 2022. A consensus report by the American Diabetes Association (ADA) and the European Association for the Study of Diabetes (EASD). Diabetologia. 2022.](https://link.springer.com/article/10.1007/s00125-022-05787-2)
- [US Preventive Services Task Force. Screening for Prediabetes and Type 2 Diabetes in Children and Adolescents: US Preventive Services Task Force Recommendation Statement. JAMA. 2022.](https://jama.jamanetwork.com/article.aspx?doi=10.1001/jama.2022.14543)
- [HAS. La chirurgie métabolique en dernier recours en cas de diabète de type 2 couplé à une obésité modérée. Communiqué de presse. 12/10/2022.](https://www.has-sante.fr/jcms/p_3376491/fr/la-chirurgie-metabolique-en-dernier-recours-en-cas-de-diabete-de-type-2-couple-a-une-obesite-moderee)
- [Kidney Disease: Improving Global Outcomes (KDIGO) Diabetes Work Group. KDIGO 2022 Clinical Practice Guideline for Diabetes Management in Chronic Kidney Disease. Kidney Int. 2022.](https://kdigo.org/guidelines/diabetes-ckd/)
- [Pop-Busui R, et al. Heart Failure: An Underappreciated Complication of Diabetes. A Consensus Report of the American Diabetes Association. Diabetes Care. 2022.](https://diabetesjournals.org/care/article/doi/10.2337/dci22-0014/147048/Heart-Failure-An-Underappreciated-Complication-of)
- {{< references/esc-cvd >}}
- [Lee CG, et al. Effect of Metformin and Lifestyle Interventions on Mortality in the Diabetes Prevention Program and Diabetes Prevention Program Outcomes Study. Diabetes Care. 2021.](https://doi.org/10.2337/dc21-1046):  
  Sujets à haut risque de diabète suivis pendant 20 ans, pas de bénéfice sur la mortalité totale à un programme intensif de modifications des habitudes de vie versus conseils de perte de poids et d'augmentation de l'activité physique.
- [Riddle MC, et al. Consensus report: definition and interpretation of remission in type 2 diabetes. Diabetologia. 2021.](https://link.springer.com/article/10.1007/s00125-021-05542-z)
- [Monnier L, et al. Updated management of dyslipidaemia in diabetes: A new step towards more stringent targets. Diabetes Epidemiology and Management. 2021.](https://doi.org/10.1016/J.DEMAN.2021.100001)
- [Valensi P, et al. Risk stratification and screening for coronary artery disease in asymptomatic patients with diabetes mellitus: Position paper of the French Society of Cardiology and the French-speaking Society of Diabetology. Diabetes & Metabolism. 2021.](https://www.sfdiabete.org/sites/www.sfdiabete.org/files/files/ressources/position_paper_sfc_sfd_march_2021_0.pdf)
- [HAS. Affection podologique & diabète : un suivi pluriprofessionnel. 2020.](https://www.has-sante.fr/jcms/p_3218144/fr/affection-podologique-diabete-un-suivi-pluriprofessionnel)
- {{< references/afef-foie-non-invasif >}}
- [INCa. Conduites à tenir devant des patients atteints d'adénocarcinomes du pancréas. Synthèse. 2019.](https://www.cancer.fr/catalogue-des-publications/synthese-conduites-a-tenir-devant-des-patients-atteints-d-adenocarcinomes-du-pancreas)
- {{< references/esc-dyslipidaemias >}}
- {{< references/esc-diabetes >}}
- [HAS, FFAB. Boulimie et hyperphagie boulimique. Recommandation de bonne pratique. Juin 2019.](https://www.has-sante.fr/jcms/c_2581436/fr/boulimie-et-hyperphagie-boulimique-reperage-et-elements-generaux-de-prise-en-charge)
- [Borel AL, et al; SFD, SFRMS, SPLF. Prise en charge du syndrome d'apnées obstructives du sommeil chez la personne vivant avec un diabète : contexte, dépistage, indications et modalités de traitement. Med Mal Metab. 2018. (PDF)](https://www.sfdiabete.org/sites/www.sfdiabete.org/files/files/ressources/position_sfd_splf_sfrms_saos_et_diab_mmm_2018.pdf)
- [Colson MH, et al; AIUS. La dysfonction érectile du diabétique. Sexologies. 2018.](https://www.sciencedirect.com/science/article/pii/S1158136018300112)
- [Massin P, et al. Référentiel pour le dépistage et la surveillance des complications oculaires du patient diabétique. Validé par la Société Francophone du Diabète (SFD) et par la Société Française d'Ophtalmologie (SFO). Med Mal Metab. 2016. (PDF)](https://www.sfdiabete.org/sites/www.sfdiabete.org/files/files/ressources/referentiel_complications_oculaires_sfd_sfo_mmm.pdf)
- [HAS. Prévention et dépistage du diabète de type 2 et des maladies liées au diabète. 2015.](https://www.has-sante.fr/jcms/c_2012494/fr/prevention-et-depistage-du-diabete-de-type-2-et-des-maladies-liees-au-diabete)
- [HAS. Guide parcours de soins Diabète de type 2 de l'adulte. 2014.](https://www.has-sante.fr/jcms/c_1735060/fr/guide-parcours-de-soins-diabete-de-type-2-de-l-adulte)
- [HAS. Stratégie médicamenteuse du contrôle glycémique du diabète de type 2. 2013.](https://www.has-sante.fr/jcms/c_1022476/fr/strategie-medicamenteuse-du-controle-glycemique-du-diabete-de-type-2)
- IDF. Oral health for people with diabetes. 2009. (PDF)

### Bibliographie en attente

- [Garabedian C, et al. Diabète antérieur à la grossesse : consensus formalisé d'experts du collège national des gynécologues et obstétriciens français et de la société française de diabétologie. Gynecol Obstet Fertil Senol. 2026. (PDF)](https://cngof.fr/app/uploads/2026/05/CFE-diabete-anterieur-2026.pdf)
- [NICE. Diabetic retinopathy: management and monitoring. NICE guideline. 2024.](https://www.nice.org.uk/guidance/ng242)
- [Sultan A, et al. Référentiel pied diabétique SFD 2024. Med Mal Metab. 2024. (PDF)](https://www.sfdiabete.org/sites/www.sfdiabete.org/files/files/ressources/referentiel_sfd_2024_0.pdf)
- [The Diabetes and Nutrition Study Group (DNSG) of the European Association for the Study of Diabetes (EASD). Evidence-based European recommendations for the dietary management of diabetes. Diabetologia 66. 2023.](https://link.springer.com/article/10.1007/s00125-023-05894-8)
- [Thivolet C, et al. Télésurveillance et diabète. Prise de position de la Société francophone du diabète (SFD). Med Mal Metab. 2021. (PDF)](https://www.sfdiabete.org/sites/www.sfdiabete.org/files/files/ressources/referentiel2021sfd_telesurveillanceetdiabete_0.pdf)

Mots-clé: diabte

{{%/sources%}}
{{% modal title="Situations perturbant l'HbA1c" id="modal-hba1c-faussee"%}}

{{< clinique/hba1c-faussee >}}

{{% /modal %}}
{{% modal title="Objectifs glycémiques selon SFD 2025" id="modal-hba1c"%}}

{{< clinique/objectifs-hba1c >}}

{{% /modal %}}
{{% modal title="Grade podologique" id="modal-grade-podologique" size="lg"%}}

{{< clinique/grade-podologique >}}

{{% /modal %}}
{{% modal title="Risque cardiovasculaire selon ESC 2025" id="modal-rcv"%}}

{{< clinique/risque-cardiovasculaire >}}

{{% /modal %}}
{{% modal title="Diabète et risque coronaire selon SFD 2021" id="modal-coronaire-diabete"%}}

{{< clinique/risque-coronaire-diabete >}}

{{% /modal %}}
{{% modal title="Dépistage du SAHOS et diabète" id="modal-saos-diabete"%}}

{{< scores/saos-diabete >}}

{{% /modal %}}
{{% modal title="Dépistage de la fibrose hépatique" id="modal-fib4"%}}

{{< scores/fib4 >}}

{{% /modal %}}
{{% modal title="Dépistage des TCA avec SCOFF-F" id="modal-scoff"%}}

{{< scores/scoff >}}

{{% /modal %}}
{{% modal title="Statines et réduction du LDL" id="modal-statine-intensite"%}}

{{< traitements/statine-intensite >}}

{{% /modal %}}
{{% modal title="Régime méditerranéen" id="modal-regime"%}}

{{< traitements/regime-mediterraneen >}}

{{% /modal %}}
{{% modal title="Metformine" id="modal-metformine"%}}

{{< traitements/metformine >}}

{{% /modal %}}
{{% modal title="Sulfamides hypoglycémiants" id="modal-su"%}}

{{< traitements/su >}}

{{% /modal %}}
{{% modal title="Gliptines" id="modal-idpp4"%}}

{{< traitements/idpp4 >}}

{{% /modal %}}
{{% modal title="Inhibiteurs du SGLT2" id="modal-isglt2"%}}

{{< traitements/isglt2 >}}

{{% /modal %}}
{{% modal title="Agonistes du récepteur GLP-1" id="modal-glp1"%}}

{{< traitements/glp1 >}}

{{% /modal %}}
{{% modal title="Insuline basale" id="modal-insuline"%}}

{{< traitements/insuline >}}

{{% /modal %}}
{{% modal title="IEC dans l'hypertension" id="modal-iec" %}}

{{< traitements/iec >}}

{{% /modal %}}
{{% modal title="ARA2 dans l'hypertension" id="modal-ara2" %}}

{{< traitements/ara2 >}}

{{% /modal %}}
{{% modal title="Vaccination anti-pneumococcique" id="modal-vaccin-pneumocoque"%}}

{{< traitements/vaccin-pneumocoque >}}

{{% /modal %}}
{{% modal title="Test de sensibilité au monofilament" id="modal-monofilament"%}}

{{< clinique/monofilament >}}

{{% /modal %}}
{{% modal title="DFG selon CKD-EPI" id="modal-ckd-epi"%}}

{{< scores/ckd-epi >}}

{{% /modal %}}
{{% modal title="Questionnaire PHQ-4" id="modal-phq4"%}}

{{< scores/phq4 >}}

{{% /modal %}}
