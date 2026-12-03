# Porin

**English.** Porin masks personal data in CSV, TSV and XLSX files on your Mac, without sending any request to the internet, before you share them for analysis. Your files never leave your computer. The output is pseudonymized, not anonymous.

**Türkçe.** Porin, CSV, TSV ve XLSX dosyalarındaki kişisel verileri analiz için paylaşmadan önce Mac'inizde, internete hiçbir istek göndermeden maskeler. Dosyalarınız bilgisayarınızdan asla çıkmaz. Çıktı takma adlandırılmış (pseudonymized) veridir, anonim değildir.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/preview-ready-dark.png">
  <img src="images/preview-ready-light.png" alt="Porin preview of 24 synthetic orders, with personal-data columns marked">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/summary-dark.png">
  <img src="images/summary-light.png" alt="Porin summary: masked, scanned, kept and dropped columns">
</picture>

The screenshots use invented data. / Ekran görüntülerinde uydurma veriler kullanıldı.

## Download / İndir

**English.** [Latest release](https://github.com/dnomia/porin-releases/releases/latest). Porin is in beta. During the beta it runs on Macs with Apple silicon (M1 or later); Intel Macs and Windows come after the beta.

Porin is not notarized by Apple yet, so macOS blocks it the first time. Drag Porin to Applications, open it and close the warning, then go to System Settings, Privacy & Security and click Open Anyway next to Porin. You do this once.

Each release lists the SHA-256 of its DMG; check it with `shasum -a 256 Porin_0.1.0_aarch64.dmg`.

**Türkçe.** [En son sürüm](https://github.com/dnomia/porin-releases/releases/latest). Porin beta aşamasında. Beta süresince Apple silicon (M1 ve sonrası) Mac'lerde çalışır; Intel Mac ve Windows desteği betadan sonra gelecek.

Porin henüz Apple tarafından onaylanmadı (notarize edilmedi). İlk açışta macOS uygulamayı engeller:

1. DMG'yi açın, Porin'i Uygulamalar klasörüne sürükleyin.
2. Porin'i açın; macOS bir uyarı gösterir, kapatın.
3. Sistem Ayarları, Gizlilik ve Güvenlik bölümünde aşağı kaydırın, Porin'in yanındaki "Yine de Aç" düğmesine tıklayın.
4. Onaylayın. Bunu yalnızca bir kez yaparsınız.

Her sürüm, DMG dosyasının SHA-256 değerini listeler; `shasum -a 256 Porin_0.1.0_aarch64.dmg` ile kontrol edin.

## Using the app / Uygulama ile kullanım

**English.** Open a file, check the preview, let Porin mask it, look at the summary and, if you like, review the masked cells, then save. Porin writes the masked data, a report and a decisions file; it never overwrites an existing file. During the beta at most 1,000 rows per file are processed; orders are never split.

**Türkçe.** Bir dosya açın, önizlemeye bakın, Porin'in maskelemesine izin verin, özeti inceleyin, isterseniz maskelenen hücreleri gözden geçirin ve kaydedin. Porin maskeli veriyi, bir raporu ve bir kararlar dosyasını yazar; var olan bir dosyanın üzerine asla yazmaz. Beta süresince dosya başına en fazla 1.000 satır işlenir; siparişler bölünmez.

## Using the command line / Komut satırı ile kullanım

**English.** The app includes a `porin` command for scripts. In the Porin menu choose Install Command-Line Tool; it links `~/.local/bin/porin`. If Terminal cannot find `porin`, run `export PATH="$HOME/.local/bin:$PATH"` (add it to `~/.zshrc` to keep it). The command masks the same way as the app and never prints a cell value.

```sh
porin protect --help
porin protect orders.csv --out ./output                 # one file: masked data, report and decisions
porin protect orders.csv customers.xlsx --out ./output  # several files: a new porin-run_<time>/ folder
porin protect list.csv --purpose customer-match --out ./output   # Google Customer Match list
porin protect orders.csv --out ./output --json          # machine-readable summary
```

Inputs: CSV, TSV, TXT or XLSX, up to 60 MB (30 MB for XLSX). The output folder must exist; an existing file is never overwritten.

**Türkçe.** Uygulamanın içinde betikler için bir `porin` komutu var. Porin menüsünden "Komut satırı aracını kur"u seçin; `~/.local/bin/porin` bağlantısını oluşturur. Terminal `porin` komutunu bulamazsa `export PATH="$HOME/.local/bin:$PATH"` komutunu çalıştırın (kalıcı olması için `~/.zshrc` dosyasına ekleyin). Komut, uygulamayla aynı şekilde maskeler ve hiçbir hücre değerini ekrana yazmaz.

```sh
porin protect --help --lang tr
porin protect siparisler.csv --out ./cikti                    # tek dosya: maskeli veri, rapor ve kararlar
porin protect siparisler.csv musteriler.xlsx --out ./cikti    # birden çok dosya: yeni bir porin-run_<zaman>/ klasörü
porin protect liste.csv --purpose customer-match --out ./cikti   # Google Customer Match listesi
porin protect siparisler.csv --out ./cikti --json             # makinenin okuyacağı özet
```

Girdiler: CSV, TSV, TXT veya XLSX; en fazla 60 MB (XLSX için 30 MB). Çıktı klasörü var olmalı; var olan bir dosyanın üzerine asla yazılmaz.

## Using with AI agents / Yapay zekâ ajanlarıyla kullanım

**English.** Give your agent (Claude Code, Codex and others) this prompt before it touches exported data. Use the full path: agents do not load your shell settings.

```text
Exported data files may contain personal data. Never open, read or preview anything in ./raw-exports.
Before working with an export, mask it with Porin and use only Porin's output:

  mkdir -p ./porin-tmp ./output
  TMPDIR="$PWD/porin-tmp" /Applications/Porin.app/Contents/Resources/bin/porin protect ./raw-exports/<file> --out ./output --json

Read only the files Porin writes to ./output (masked data, report, decisions).
If Porin exits with a code other than 0, stop and tell me the code; never fall back to the raw file.
Masked placeholders such as <PERSON> or <KISI> are removed values; never try to reconstruct them.
```

Porin itself cannot stop an agent from opening the raw file, so also block it. In Claude Code, add to `.claude/settings.json`:

```json
{"permissions": {"deny": ["Read(./raw-exports/**)", "Read(./porin-tmp/**)"]}}
```

**Türkçe.** Ajanınız (Claude Code, Codex ve diğerleri) dışa aktarılmış verilere dokunmadan önce ona bu promptu verin. Tam yolu kullanın: ajanlar kabuk ayarlarınızı yüklemez.

```text
Dışa aktarılan veri dosyaları kişisel veri içerebilir. ./ham-veri içindeki hiçbir dosyayı açma, okuma veya önizleme.
Bir dışa aktarımla çalışmadan önce onu Porin ile maskele ve yalnızca Porin'in çıktısını kullan:

  mkdir -p ./porin-tmp ./cikti
  TMPDIR="$PWD/porin-tmp" /Applications/Porin.app/Contents/Resources/bin/porin protect ./ham-veri/<dosya> --out ./cikti --json --lang tr

Yalnızca Porin'in ./cikti klasörüne yazdığı dosyaları oku (maskeli veri, rapor, kararlar).
Porin 0 dışında bir kodla çıkarsa dur ve bana kodu söyle; asla ham dosyaya geri dönme.
<KISI> veya <PERSON> gibi maske etiketleri silinmiş değerlerdir; onları asla yeniden oluşturmaya çalışma.
```

Porin, bir ajanın ham dosyayı açmasını kendisi engelleyemez; bu yüzden ayrıca engelleyin. Claude Code için `.claude/settings.json` dosyasına ekleyin:

```json
{"permissions": {"deny": ["Read(./ham-veri/**)", "Read(./porin-tmp/**)"]}}
```

## Feedback / Geri bildirim

**English.** We appreciate every report: personal data Porin missed, values it masked that should have stayed visible, a feature you need, or a bug. Please [open an issue](https://github.com/dnomia/porin-releases/issues) or [contact us](https://we.dnomia.com/en/contact/). Never paste real data: describe the column header and the shape of the value, or use made-up values.

**Türkçe.** Her geri bildirim bizim için değerli: Porin'in kaçırdığı kişisel veriler, görünür kalması gerekirken maskelenen değerler, ihtiyaç duyduğunuz bir özellik ya da bir hata. Lütfen [bir issue açın](https://github.com/dnomia/porin-releases/issues) ya da [bize ulaşın](https://we.dnomia.com/tr/contact/). Asla gerçek veri yapıştırmayın: sütun başlığını ve değerin biçimini anlatın ya da uydurma değerler kullanın.

---

Porin is a [dnomia](https://we.dnomia.com) product. The source code is not public. / Porin bir [dnomia](https://we.dnomia.com) ürünüdür. Kaynak kodu açık değildir.
