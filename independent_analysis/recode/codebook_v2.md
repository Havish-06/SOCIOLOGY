# Codebook v2: labels from published schemes

Replaces the team's own labels (sacred list, norm list, topic list, roast/crude/observational, stigma ladder,
outcome names) with labels taken from published coding schemes. Code **from the joke as performed** (section B, K
and N of the case file), except where a field says "from the reaction".

## 1. Moral foundations violated by the joke (Graham, Haidt & Nosek 2009; Haidt 2012)

Code every foundation the joke itself could be read as violating, judged from its content and butt, not from what
objectors claimed. More than one allowed; `none` if none.

| Code | The joke… |
|---|---|
| `care` | makes light of harm, suffering or cruelty to the vulnerable (victims, children, the disabled, the dead) |
| `fairness` | mocks a group's claim to equal treatment or rights (e.g. reservation), or mocks cheating victims |
| `loyalty` | disparages a group's nation, region, community or in-group, or celebrates betrayal of it |
| `authority` | disrespects a leader, office-holder, parent or tradition |
| `sanctity` | degrades something treated as pure or holy: deities, religious practices or symbols, revered icons, the body and sex in a degrading way, the dead |

Also record **`mft_objectors`**: the foundation(s) the objectors invoked, **from the reaction** (section E). This lets
us compare what the joke did with what objectors claimed.

## 2. Taboo domain (Allan & Burridge 2006, *Forbidden Words*, ch. 1)

| Code | Domain |
|---|---|
| `body` | bodies and their effluvia |
| `sex` | organs and acts of sex, micturition, defecation |
| `disease_death` | diseases, death and killing |
| `sacred_naming` | naming, addressing, touching and viewing persons and sacred beings, objects and places |
| `food` | food gathering, preparation and consumption |
| `none` | the joke touches no taboo domain (e.g. ordinary political criticism) |

The joke's subject (politics, caste, region…) is recorded as **free text** (`subject`), not as a label.

## 3. Humour type (Long & Graesser 1988), plus published genre codes

`humour_type` (Long & Graesser's categories; more than one allowed): `irony` · `satire` · `sarcasm` ·
`overstatement_understatement` · `self_deprecation` · `teasing` · `reply_to_rhetorical_question` ·
`clever_reply` · `double_entendre` · `transformed_frozen_expression` · `pun`

Kept from published sources:
- `dark`: yes/no. A grave subject **and** the laugh comes from that gravity (Willinger et al. 2017).
- `satire_type`: juvenalian / horatian / none (Holbert et al. 2011).
- `sexual_humour`: yes/no. Ruch's (1992) sexual content factor (3 WD humour test).

## 4. Stigma components (Link & Phelan 2001), from the reaction

Code each yes/no for what happened **to the comedian** during the controversy:

| Code | Present when |
|---|---|
| `lp_label` | the comedian is singled out and named as different ("anti-national", "anti-Hindu") |
| `lp_stereotype` | the label is linked to negative traits (dangerous, traitor, corrupting) |
| `lp_separation` | an "us vs them" line is drawn: calls to boycott, unfollow, ban, "send to Pakistan" |
| `lp_status_loss` | real loss: shows cancelled, venues or platforms lost, FIRs, summons, arrest, assault |
| `lp_power` | the people doing it hold power: state, ruling party, police, commission, platform |

`stigma_full` = yes only if all five are yes (Link & Phelan's definition).

## 5. Sanctions (Radcliffe-Brown 1934, "Social sanction")

From the reaction:
- `organised_sanction`: yes/no. Imposed by a recognised authority through a procedure: police, courts,
  commissions, administrative bodies (our "legal").
- `diffuse_sanction`: online / force. Spontaneous sanction by members of the public: `online` = disapproval only;
  `force` = threats, disruption, vandalism, assault, forced apology (our "extra-legal").

Mapping to the old outcomes: online only = no organised, diffuse online · legal = organised, diffuse online ·
extra-legal = no organised, diffuse force · both = organised, diffuse force.
