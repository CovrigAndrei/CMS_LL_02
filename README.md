# Lucrarea de laborator nr. 2. Introducere în WordPress
# Covrig Andrei, grupa I2301
# 2026

## Scopul lucrării
Instalarea WordPress într-un mediu local, familiarizarea cu panoul de administrare, modificarea aspectului site-ului prin teme și extinderea funcționalității acestuia cu ajutorul plugin-urilor.

## Condiții
### Pasul 1. Pregătirea mediului

Pentru început, am pregătit mediul necesar instalării WordPress. Am instalat pachetul `XAMPP` și, după finalizare, am pornit modulele `Apache` și `MySQL`.

![XAMPP](./images/image01.png)

M-am asigurat că serverul funcționa corect accesând adresa `http://localhost`, care s-a deschis fără probleme. Apoi am intrat în `phpMyAdmin` și am creat o bază de date nouă, pe care am numit-o `wp_project_test`.

![phpMyAdmin](./images/image02.png)

### Pasul 2. Instalarea WordPress

După configurarea mediului, am descărcat arhiva WordPress de pe site-ul oficial și am dezarhivat fișierele în directorul `htdocs`. În browser, am accesat `http://localhost`, unde a pornit automat procesul de instalare. Am completat datele necesare — numele bazei de date, utilizatorul și parola — și am finalizat instalarea.

![WordPress](./images/image03.png)

### Pasul 3. Setările inițiale ale site-ului

După autentificarea în panoul de administrare, am accesat meniul `Settings` → `General`, unde am modificat numele site-ului și am setat fusul orar corect. 

![WordPress_Settings_General](./images/image04.png)

În secțiunea `Settings` → `Permalinks`, am selectat structura `Post name` pentru a obține link-uri mai clare și mai prietenoase.

![WordPress_Settings_Permalinks](./images/image05.png)

### Pasul 4. Lucrul cu teme

Pentru personalizarea aspectului, am deschis secțiunea `Appearance` → `Themes`. De acolo am instalat o temă nouă din catalogul oficial, alegând tema `Astra`. După activare, am observat imediat schimbările vizuale ale site-ului. 

![Astra](./images/image06.png)

În meniul `Appearance` → `Customize`, am configurat elementele principale: 
1. Am încărcat un logo;
2. Am ajustat schema de culori;
3. Am modificat titlul și descrierea site-ului.

![Astra_Customize](./images/image07.png)

### Pasul 5. Lucrul cu plugin-uri

În continuare, am trecut la extinderea funcționalităților WordPress. În `Plugins` → `Add New`, am instalat și activat două plugin-uri:

- `Classic Editor`, pentru a putea folosi editorul clasic de postări;

- `Contact Form 7`, pentru a crea formulare de contact.

![Plugins](./images/image08.png)

După instalare, am verificat funcționalitățile: 
1. Am creat o postare folosind `Classic Editor`;
2. Am generat un formular nou cu `Contact Form 7`. 

Apoi, în `Plugins` → `Installed Plugins`, am dezactivat unul dintre plugin-uri pentru a observa cum dispare funcționalitatea aferentă.

### Pasul 6. Crearea de conținut

Pentru a completa partea practică, am creat o pagină numită `Contacte`, în care am inserat formularul generat anterior. 

![Form](./images/image09.png)

Am adăugat și câteva postări pe blog, pentru a testa modul în care tema afișează conținutul.

![Posts](./images/image10.png)

## Întrebări de control

1. Ce face o temă în WordPress și ce face un plugin?

Tema reprezintă stratul vizual al site-ului. Ea controlează estetica, adică tot ce ține de paleta de culori, tipografie, poziționarea barelor laterale și designul antetului sau al subsolului.
Pe de altă parte, plugin-urile sunt module de software care se adaugă peste instalarea de bază pentru a introduce funcționalități noi.

2. De ce nu se pierde conținutul site-ului atunci când se schimbă tema?

WordPress funcționează prin separarea strictă a conținutului de design. Tot ceea ce scriem și toate fișierele media pe care le încărcăm sunt salvate într-o bază de date MySQL, care este independentă de fișierele de design ale temei. Tema este doar un șablon care preia informațiile din baza de date și le afișează într-un anumit stil.

3. Cum se poate modifica aspectul site-ului fără a edita codul?

Cea mai accesibilă metodă de modifica aspectul site-ului fără a edita codul este utilizarea secțiunii de Personalizare (Customizer) din panoul de administrare, unde putem modifica elemente vizuale de bază prin simple click-uri și meniuri vizuale.

## Bibliografie
1. Сoleman, J. and Messenlehner, B. 2019. Building Web Apps with WordPress: WordPress as 
an Application Framework. O'Reilly Media
2. Williams, B., Damstra, D. and Stern, H., 2013. Professional WordPress: Design and 
Development. 2nd ed. Indianapolis: Wrox.
3. [WordPress.org, n.d. WordPress Developer Resources. ](https://developer.wordpress.org/)