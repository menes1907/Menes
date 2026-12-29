# aimenes: kullanım kılavuzu

Bu klasörde Ponytail var. Claude'a **kod yazdırırken** kodu kısa ve sade tutar.
Tez yazımına veya literatür taramasına katkısı yoktur.

## En kolay yol: claude.ai/code (kurulum yok)

Menes deposuyla, `claude/youthful-euler-qr378i` dalında bir oturum açın ve isteğinizin başına şunu ekleyin:

> aimenes/ponytail/skills/ponytail/SKILL.md dosyasını oku ve ona göre çalış.

## Kendi bilgisayarınızda

Git, Node.js ve Claude Code kurulu olmalı. Yalnızca ilk seferde:

```bash
git clone -b claude/youthful-euler-qr378i https://github.com/menes1907/Menes
cd Menes/aimenes
claude plugin marketplace add ./ponytail --scope project
claude plugin install ponytail@ponytail --scope project
```

Sonraki her kullanımda `Menes/aimenes` klasöründe `claude` yazın. Ponytail kendiliğinden devrededir.

## Örnek istekler

- "veri.xlsx dosyasında iki grubun yaş ortalamasını karşılaştıran basit bir kod yaz."
- "Bu tabloda yinelenen hastaları bul, eksik değerleri listele. Dosyanın aslını değiştirme."
- "Bu analiz kodunu kontrol et, sonucu bozabilecek bir hata var mı?"

## Komutlar (bilgisayarda kurulunca)

| Komut | Ne yapar |
|---|---|
| `/ponytail-review` | Son değişikliği kontrol eder |
| `/ponytail-audit` | Tüm projeyi kontrol eder |
| `/ponytail off` | Kapatır |
| `/ponytail full` | Yeniden açar |

Komutlar `/ponytail:ponytail-review` gibi önekli de görünebilir.

## Dikkat

- Hasta verisini paylaşmadan önce ad, TC kimlik ve protokol numaralarını silin. Veri dosyalarını bu depoya eklemeyin.
- Ponytail kodu sadeleştirir, doğru istatistik testini seçtiğinizi garanti etmez. Testi danışmanınızla veya bir istatistikçiyle doğrulayın.
