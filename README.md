# Porin

**English.** Porin masks personal data in CSV, TSV and XLSX files on your Mac, without sending any request to the internet, before you share them for analysis. Your files never leave your computer.

**Download:** [Latest release](https://github.com/dnomia/porin-releases/releases/latest). Porin is in beta. During the beta it runs on Macs with Apple silicon (M1 or later); Intel Macs and Windows come after the beta.

**First open:** Porin is not notarized by Apple yet, so macOS blocks it the first time. Drag Porin to Applications, open it and close the warning, then go to System Settings, Privacy & Security and click Open Anyway next to Porin. You do this once.

The output is pseudonymized, not anonymous.

**Command line (CLI):** the app includes a `porin` command for scripts and AI agents. It masks the same way as the app and never prints a cell value.

```sh
alias porin="/Applications/Porin.app/Contents/Resources/bin/porin"   # add to ~/.zshrc to keep it
porin protect --help
porin protect orders.csv --out ./output                 # one file: masked data, report and decisions
porin protect orders.csv customers.xlsx --out ./output  # several files: a new porin-run_<time>/ folder
porin protect list.csv --purpose customer-match --out ./output   # Google Customer Match list
porin protect orders.csv --out ./output --json          # machine-readable summary
```

Inputs: CSV, TSV, TXT or XLSX, up to 60 MB (30 MB for XLSX). The output folder must exist; an existing file is never overwritten. During the beta at most 1,000 rows per file are processed; orders are never split.

**For AI agents (Claude Code, Codex and others):** give your agent this prompt before it touches exported data. Use the full path: agents do not load your shell alias.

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

**Türkçe.** Porin, CSV, TSV ve XLSX dosyalarındaki kişisel verileri analiz için paylaşmadan önce Mac'inizde, internete hiçbir istek göndermeden maskeler. Dosyalarınız bilgisayarınızdan asla çıkmaz.

**İndir:** [En son sürüm](https://github.com/dnomia/porin-releases/releases/latest). Porin beta aşamasında. Beta süresince Apple silicon (M1 ve sonrası) Mac'lerde çalışır; Intel Mac ve Windows desteği betadan sonra gelecek.

**İlk açılış:** Porin henüz Apple tarafından onaylanmadı (notarize edilmedi). İlk açışta macOS uygulamayı engeller:

1. DMG'yi açın, Porin'i Uygulamalar klasörüne sürükleyin.
2. Porin'i açın; macOS bir uyarı gösterir, kapatın.
3. Sistem Ayarları, Gizlilik ve Güvenlik bölümünde aşağı kaydırın, Porin'in yanındaki "Yine de Aç" düğmesine tıklayın.
4. Onaylayın. Bunu yalnızca bir kez yaparsınız.

Çıktı takma adlandırılmış (pseudonymized) veridir, anonim değildir.

**Komut satırı (CLI):** uygulamanın içinde betikler ve yapay zekâ ajanları için bir `porin` komutu var. Uygulamayla aynı şekilde maskeler ve hiçbir hücre değerini ekrana yazmaz.

```sh
alias porin="/Applications/Porin.app/Contents/Resources/bin/porin"   # kalıcı olması için ~/.zshrc dosyasına ekleyin
porin protect --help --lang tr
porin protect siparisler.csv --out ./cikti                    # tek dosya: maskeli veri, rapor ve kararlar
porin protect siparisler.csv musteriler.xlsx --out ./cikti    # birden çok dosya: yeni bir porin-run_<zaman>/ klasörü
porin protect liste.csv --purpose customer-match --out ./cikti   # Google Customer Match listesi
porin protect siparisler.csv --out ./cikti --json             # makinenin okuyacağı özet
```

Girdiler: CSV, TSV, TXT veya XLSX; en fazla 60 MB (XLSX için 30 MB). Çıktı klasörü var olmalı; var olan bir dosyanın üzerine asla yazılmaz. Beta süresince dosya başına en fazla 1.000 satır işlenir; siparişler bölünmez.

**Yapay zekâ ajanları için (Claude Code, Codex ve diğerleri):** ajanınız dışa aktarılmış verilere dokunmadan önce ona bu promptu verin. Tam yolu kullanın: ajanlar kabuktaki alias'ı yüklemez.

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

**Verify the download / İndirmeyi doğrulayın:** each release lists the SHA-256 of its DMG; check it with `shasum -a 256 Porin_0.1.0_aarch64.dmg`.

Porin is a dnomia product. The source code is not public. / Porin bir dnomia ürünüdür. Kaynak kodu açık değildir.
