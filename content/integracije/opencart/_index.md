---
title: "OpenCart integracija"
description: "Nastavitve za integracijo Čebelce BIZ s spletno trgovino OpenCart"
weight: 30
toc: true
---

# Dodatek za spletne trgovine OpenCart

OpenCart je priljubljena platforma za spletne trgovine. S tem dodatkom lahko avtomatsko kreirate račune, predračune ali skladiščne dokumente v Čebelca BIZ na podlagi naročil iz vaše OpenCart trgovine.

## Nastavitve dodatka

Za pravilno delovanje integracije morate v OpenCart dodatku nastaviti sledeče parametre:

### Osnovne nastavitve

**API Key**  
API Ključ. Dobite ga v Čebelci na Nastavitve > Nastavitve dostopa

**API domain**  
www.cebelca.biz

**APP Name**  
Cebelca BIZ

### Nastavitve dokumentov

**Document to make**  
Kateri dokument naj se kreira (račun, predračun, prodaja v skladišču).

**Proforma days valid**  
Če se kreirajo predračuni, koliko dni naj bodo veljavni.

**Customer general payment period**  
Koliko dni naj imajo vnešene avtomatsko dodane stranke za rok plačila.

### Prikazne nastavitve

**Display product option in product title**  
Ali naj prikaže opcije produkta v nazivu pri postavki računa / predračuna?

**Partial sum label**  
Besedilo pri delnem seštevku ki loči artikle od poštnine. Če je prazno ni ločitve in delnega seštevka.

### Davčne nastavitve

**Round calculated taxrate to**  
Na koliko decimalk naj preračuna DDV stopnjo (ker jo mora preračunati iz cen). V Sloveniji 1 ali 0 (9.5 ali 22).

**Round calcluated netprice to**  
Na koliko decimalk naj program preračuna neto ceno. Priporočljivo 4.

**Tax rate on shipping**  
Kakšen je DDV na poštnino. Običajno 22.

### Skladiščne nastavitve

**From warehouse id**  
Če program naredi prodajo v skladišču, iz katerega skladišča naj vzame izdelke.

### Dodatne možnosti

**Use shop document numbers**  
Ali naj uporabi številke iz trgovine ali jih generira na strani Čebelce. Priporočljivo "Ne".

**Create invfox document on status**  
Ob katerem status naročila naj se naredi dokument (račun, predračun, skladiščna prodaja)? Npr. "Processed".

**Create payment on status**  
Ob katerem statusu naj se označi da je naročilo plačano. Npr. "Complete".

## Povezane teme

- [Shopify integracija](../shopify/)
- [WooCommerce integracija](../woocommerce/)
- [Webhook integracija](../webhook/)