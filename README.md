<p align="center">
  <img src="images/logo.png" width="96" alt="Kubo logo">
</p>

<h1 align="center">Kubo</h1>

<p align="center">
  <b>One platform for your stock and daily sales</b><br>
  <i>Një platformë e vetme për stokun dhe shitjet e përditshme</i>
</p>

<p align="center">
  <a href="https://github.com/cybernet-al/kubo/releases/latest"><b>Download for Windows</b></a>
  &nbsp;·&nbsp; <a href="#english">English</a>
  &nbsp;·&nbsp; <a href="#shqip">Shqip</a>
</p>

![Kubo dashboard with stock value, low stock and the latest documents](images/dashboard.png)

## English

Kubo is a Windows app for shops and warehouses. It records what you buy and sell, keeps the stock right, and shows what you earn on sales. Your data stays on your own PC, and daily work needs no internet.

### What it does

- **Purchases and sales:** scan a barcode or type a code, then print the invoice or save it as PDF. If your license includes it, invoices also show the logo of your shop.
- **Products:** codes, barcodes, photos, categories, brands, purchase and sale prices, and a minimum stock for each product.
- **Warehouses:** keep stock in several warehouses, shops or vans, move goods between them, and do stock counts.
- **Reports:** purchases, sales, profit on sales, and damaged or internally used goods, for any dates.
- **Excel:** import products from Excel or CSV, and export products, movements and a reorder list.
- **Lek and euro:** set your own exchange rate and VAT, with the rates of Albania and Kosovo ready to choose. Albanian VAT changes to 21% by itself on 1 January 2027.
- **Several PCs:** press "Sync now" on each linked PC to combine its entries with the main PC over your local network. With the new sync codes, the data between the PCs is encrypted.
- **Automatic backups:** made every hour while the app is open. The last 14 are kept, plus one a day for 14 days.
- **Albanian and English,** in light or dark mode.

| Sales invoice | Reports |
| --- | --- |
| ![Sales invoice with three products](images/sales-invoice.png) | ![Report with purchases, sales and profit](images/reports.png) |

### Install

You need 64-bit Windows 10 or 11 and a license key.

1. Open the [latest release](https://github.com/cybernet-al/kubo/releases/latest) and download the file that ends in `x64-setup.exe`.
2. Run it. Windows may warn about an unknown publisher. If you downloaded the file from this page, choose **More info**, then **Run anyway**.
3. Connect the PC to the internet, enter your license key and create the admin account.

### Connect more PCs

Every PC needs Kubo and a license. One key can cover several PCs, if your license allows it. Do this on the first screen after the license key, before an account is created:

1. **On the main PC:** open the gear at the top right and choose **Connect PCs**, then **This is the main PC**. Write down its name and the sync code. Then create the admin account.
2. **On each other PC:** open the same gear, choose **Connect to the main PC**, and enter that name and code. Accounts, products and stock come from the main PC.
3. Keep Kubo open on the main PC while the others sync.

Is Kubo already in use on these PCs? Then your provider connects them.

Kubo was called CyberStock before version 0.13.0. The update replaces it and keeps your data.

### Updates

When a new version is out, Kubo offers it after an admin signs in. It makes a backup first, then updates and opens again. If you use several linked PCs, update all of them.

- **Update every PC before 1 January 2027.** Versions 0.13.2 and older keep printing 20% VAT.
- **From version 0.16.0,** connect each PC to the internet once after the update, so its license can be checked. Keys that start with `INV1` no longer work: ask support for a new one. Your data stays.

### Who can do what

| Role | Can |
| --- | --- |
| Staff | Record purchases, sales and transfers, see reports, export to Excel |
| Manager | Also manage products, add warehouses and contacts, count stock, import from Excel |
| Admin | Also manage users, the license, settings and updates |

Your provider sets up Google Drive backups, restores a backup, and changes the connection between PCs that are already in use.

### Shortcuts

| Key | Action |
| --- | --- |
| `Ctrl` + `K` | Search products |
| `Ctrl` + `N` | New product |
| `F3` | Purchase invoice |
| `F4` | Sales invoice |

### License

Kubo is commercial software and needs a license key from your provider. Kubo needs the internet when you enter the key, and again at least once every 30 days. The license sets how many PCs and users you can have. This page holds the installers; the source code is not public.

Questions, a license key or help: [info@cybernet.al](mailto:info@cybernet.al) or [+355 69 891 9955](tel:+355698919955)

Found a problem? You can also [open an issue](https://github.com/cybernet-al/kubo/issues). Issues are public, so please leave out license keys, passwords and customer data.

---

## Shqip

Kubo është aplikacion për Windows për dyqane dhe magazina. Regjistron blerjet dhe shitjet, i mban sasitë të sakta dhe tregon sa fitoni nga shitjet. Të dhënat qëndrojnë në PC-në tuaj dhe puna e përditshme nuk kërkon internet.

### Çfarë bën

- **Blerje dhe shitje:** skanoni barkodin ose shkruani kodin, pastaj printoni faturën ose ruajeni si PDF. Nëse licenca juaj e përfshin, faturat kanë edhe logon e dyqanit tuaj.
- **Produkte:** kode, barkode, foto, kategori, marka, çmime blerjeje e shitjeje dhe stok minimal për çdo produkt.
- **Magazina:** mbani mallin në disa magazina, dyqane ose furgonë, transferoni mes tyre dhe bëni inventarin.
- **Raporte:** blerjet, shitjet, fitimi nga shitjet, dëmtimet dhe përdorimi i brendshëm, për çdo periudhë.
- **Excel:** importoni produkte nga Excel ose CSV, dhe eksportoni produktet, lëvizjet dhe listën për porosi.
- **Lekë dhe euro:** vendosni vetë kursin dhe TVSH-në, me normat e Shqipërisë dhe Kosovës gati për zgjedhje. TVSH-ja e Shqipërisë kalon vetë në 21% më 1 janar 2027.
- **Disa PC:** shtypni "Sinkronizo" në çdo PC të lidhur për t'i bashkuar të dhënat e tij me PC-në kryesore në rrjetin lokal. Me kodet e reja të sinkronizimit, të dhënat mes PC-ve janë të shifruara.
- **Kopje rezervë automatike:** çdo orë sa kohë aplikacioni është i hapur. Ruhen 14 të fundit dhe nga një në ditë për 14 ditë.
- **Shqip dhe anglisht,** me pamje të çelët ose të errët.

### Instalimi

Ju duhet Windows 10 ose 11 (64-bit) dhe një çelës licence.

1. Hapni [versionin e fundit](https://github.com/cybernet-al/kubo/releases/latest) dhe shkarkoni skedarin që mbaron me `x64-setup.exe`.
2. Hapeni. Windows mund të paralajmërojë për botues të panjohur. Nëse e keni shkarkuar nga kjo faqe, zgjidhni **More info**, pastaj **Run anyway**.
3. Lidheni PC-në me internetin, shkruani çelësin e licencës dhe krijoni llogarinë e administratorit.

### Lidhja e disa PC-ve

Çdo PC duhet të ketë Kubo-n dhe një licencë. Një çelës mund të vlejë për disa PC, nëse e lejon licenca juaj. Bëjeni këtë në ekranin e parë pas çelësit të licencës, para se të krijohet një llogari:

1. **Në PC-në kryesore:** hapni ingranazhin lart djathtas dhe zgjidhni **Lidhja e PC-ve**, pastaj **Kjo është PC-ja kryesore**. Shkruani diku emrin e saj dhe kodin e sinkronizimit. Pastaj krijoni llogarinë e administratorit.
2. **Në çdo PC tjetër:** hapni të njëjtin ingranazh, zgjidhni **Lidhu me PC-në kryesore** dhe vendosni atë emër dhe kod. Llogaritë, produktet dhe stoku vijnë nga PC-ja kryesore.
3. Mbajeni Kubo-n të hapur në PC-në kryesore kur sinkronizohen të tjerat.

E përdorni tashmë Kubo-n në këto PC? Atëherë lidhjen e bën shitësi juaj.

Para versionit 0.13.0 Kubo quhej CyberStock. Përditësimi e zëvendëson dhe i ruan të dhënat.

### Përditësimet

Kur ka version të ri, Kubo e ofron pasi hyn një administrator. Së pari bën një kopje rezervë, pastaj përditësohet dhe hapet përsëri. Nëse keni disa PC të lidhura, përditësojini të gjitha.

- **Përditësoni çdo PC para 1 janarit 2027.** Versionet 0.13.2 e më të vjetra vazhdojnë të printojnë TVSH 20%.
- **Nga versioni 0.16.0,** lidheni çdo PC një herë me internetin pas përditësimit, që të kontrollohet licenca. Çelësat që fillojnë me `INV1` nuk punojnë më: kërkoni një të ri te suporti. Të dhënat tuaja mbeten.

### Kush çfarë mund të bëjë

| Roli | Mund të |
| --- | --- |
| Staff | Regjistrojë blerje, shitje dhe transferime, shohë raportet, eksportojë në Excel |
| Manager | Gjithashtu menaxhojë produktet, shtojë magazina dhe kontakte, bëjë inventarin, importojë nga Excel |
| Admin | Gjithashtu menaxhojë përdoruesit, licencën, cilësimet dhe përditësimet |

Shitësi juaj konfiguron kopjet rezervë në Google Drive, rikthen të dhënat nga një kopje rezervë dhe ndryshon lidhjen mes PC-ve që janë tashmë në përdorim.

### Shkurtoret

| Tasti | Veprimi |
| --- | --- |
| `Ctrl` + `K` | Kërko produkte |
| `Ctrl` + `N` | Produkt i ri |
| `F3` | Faturë blerje |
| `F4` | Faturë shitje |

### Licenca

Kubo është program me pagesë dhe kërkon çelës licence nga shitësi juaj. Kubo kërkon internet kur shkruani çelësin dhe të paktën një herë në 30 ditë. Licenca cakton sa PC dhe përdorues mund të keni. Kjo faqe përmban instaluesit; kodi burimor nuk është publik.

Pyetje, çelës licence ose ndihmë: [info@cybernet.al](mailto:info@cybernet.al) ose [+355 69 891 9955](tel:+355698919955)

Keni një problem? Mund të na shkruani [edhe këtu](https://github.com/cybernet-al/kubo/issues). Mesazhet janë publike, prandaj mos shkruani çelësa licence, fjalëkalime ose të dhëna klientësh.

---

© 2026 Cybernet.al
