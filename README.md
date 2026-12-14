# Viatge a Canàries

**Nom:** Mei Moscoso Carrillo 
**Centre:** Puig Castellar
**Destinació:** Tenerife, Illes Canàries  
**Durada:** 7 dies  
**Punt de sortida i arribada:** Barcelona  
**Pressupost màxim:** 1.500 €

---

# Fase 1. Gmail: configuració del correu

## 1. Sis eines de Google

| Eina | Propòsit | Públic objectiu |
|---|---|---|
| Gmail | Enviar, rebre i organitzar correus electrònics. | Estudiants, professorat, treballadors i públic general. |
| Google Drive | Emmagatzemar fitxers al núvol i compartir-los. | Estudiants, professorat, equips de treball i empreses. |
| Google Maps | Consultar mapes, trobar llocs i planificar rutes. | Viatgers, conductors, negocis i públic general. |
| Google Calendar | Organitzar esdeveniments, cites i recordatoris. | Estudiants, professorat, treballadors i equips. |
| Google Docs | Crear, editar i compartir documents de text. | Estudiants, professorat i persones que treballen amb documents. |
| Google Sheets | Crear fulls de càlcul, fer operacions i elaborar gràfics. | Estudiants, empreses i persones que necessiten organitzar dades. |

## 2. Diferències entre IMAP i POP3

IMAP i POP3 són protocols per rebre correus electrònics. 
  -  **IMAP** manté els missatges al servidor i sincronitza els canvis entre diversos dispositius.
  -  **POP3** descarrega els missatges a un dispositiu i, segons la configuració, pot eliminar-ne la còpia del servidor.

  MAP és pràctic quan es consulta el correu des de diferents dispositius; POP3 s'utilitza principalment per descarregar els missatges.

## 3. Crear l'etiqueta `institut`

**Objectiu:** crear una etiqueta anomenada `institut` i posar-la de color verd per identificar els correus relacionats amb el centre.

**Passos:**

1. Obrir Gmail amb el compte del centre.
2. Al menú lateral, buscar l'apartat **Etiquetes**.
3. Seleccionar **Crea una etiqueta**.
4. Escriure `institut` i confirmar.
5. Obrir el menú de tres punts de l'etiqueta.
6. Seleccionar el color verd.

![Etiqueta institut](imagen_2026-12-14_022521114.png)

## 4. Crear els cinc filtres

Els filtres de Gmail permeten aplicar accions automàtiques als missatges que compleixen unes condicions.

| Filtre | Condició | Acció |
|---|---|---|
| 1 | El missatge conté `puig`. | Aplicar l'etiqueta `institut`. |
| 2 | El missatge conté `publicitat`. | Ometre la safata d'entrada i classificar-lo com a promoció, tal com indica l'enunciat. |
| 3 | Missatge de `rusben@elpuig.xeill.net`. | Marcar-lo com a important. |
| 4 | Missatge de `caridadcastillo@elpuig.xeill.net`. | Marcar-lo com a important. |
| 5 | Missatge de `moscosomei@elpuig.xeill.net`. | Marcar-lo com a destacat. |

**Passos per crear cada filtre:**

1. Obrir Gmail.
2. Fer clic a les opcions de cerca avançada.
3. Escriure la condició del filtre (per exemple, `puig`).
4. Seleccionar **Crea un filtre**.
5. Marcar l'acció que correspongui.
6. Guardar el filtre.
7. Repetir el procés per a la resta de filtres.

![Filtre puig](image.png)

## 5. Activar la resposta automàtica de vacances

Gmail permet enviar una resposta automàtica quan arriba un correu durant un període d'absència.

**Text que demana la pràctica:**

`Estic de vacances!`

**Passos:**

1. Obrir Gmail.
2. Entrar a **Configuració** i seleccionar **Mostra tota la configuració**.
3. Buscar l'apartat **Resposta automàtica**.
4. Activar-la.
5. Escriure el missatge `Estic de vacances!`.
6. Indicar les dates d'inici i finalització que corresponguin.
7. Guardar els canvis.

![Configuració de la resposta automàtica](imagen_2026-12-14_034946430.png)

---

# Fase 2. Comprovar l'accés al correu

## 1. Comprovar si IMAP està activat

Al compte de Gmail del centre:

1. Obrir Gmail.
2. Entrar a **Configuració** → **Mostra tota la configuració**.
3. Obrir la pestanya **Reenviament i correu POP/IMAP**
4. Comprovar l'estat de l'accés IMAP.

![Captura:](imagen_2026-12-14_040914649.png)

## 2. Prova d'enviament entre dos comptes

S'utilitzaran el compte del centre i un compte secundari.

**Captures:**  
![]()

## 3. SPF, DKIM i DMARC

Aquests tres mecanismes ajuden a comprovar que els correus d'un domini són legítims i redueixen la possibilitat de suplantació d'identitat.

| Mecanisme | Funció |
|---|---|
| SPF | Indica quins servidors estan autoritzats a enviar correus en nom d'un domini. |
| DKIM | Afegeix una signatura digital al missatge perquè se'n pugui comprovar l'autenticitat i que no s'ha modificat. |
| DMARC | Estableix com s'han de tractar els missatges que no superen les comprovacions SPF o DKIM i permet obtenir informes. |

**Comprovació:** obrir el correu de prova rebut, consultar-ne l'opció **Mostra l'original** i localitzar els resultats d'autenticació SPF, DKIM i DMARC.

**Resultats reals:**

| Comprovació | Resultat |
|---|---|
| SPF | [] |
| DKIM | [] |
| DMARC | [] |

**Captura:**





> No consigo mas que esto profe. Las fotos dejaron de aparecer y no puedo poner nuevas, no se porque.
