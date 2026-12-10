<p align="right">
  <a href="./README.md"><img src="https://img.shields.io/badge/EN-English-555555?style=flat-square" height="20" alt="English" /></a>
  <img src="https://img.shields.io/badge/TR-aktif-0A66C2?style=flat-square" height="20" alt="Türkçe" />
</p>

# MAC Spoofing Detector (Network Anomaly Detection)

ARP tablosunu periyodik olarak izleyen ve bir IP adresine ait MAC adresi değiştiğinde uyarı veren hafif bir Java aracıdır. ARP spoofing / MAC klonlama saldırılarının basit bir göstergesini yakalamayı amaçlar.

## Nasıl Çalışır?

1. İşletim sistemini algılar ve ARP tablosunu okur (`arp -a` Windows, `arp -n` Linux/macOS).
2. Her satırı regex ile doğrular ve IP ↔ MAC eşleşmesini çıkarır.
3. İlk görülen IP-MAC eşleşmelerini bellekte saklar.
4. 5 saniyede bir tabloyu yeniden okur. Bilinen bir IP için MAC adresi değişmişse konsola alarm basar:

```
 SPOOFING TESPİT EDİLDİ!
IP: 192.168.1.1
Eski MAC: aa-bb-cc-dd-ee-ff
Yeni MAC: 11-22-33-44-55-66
-----------------------------
```

## Gereksinimler

- JDK 17 veya üzeri (harici bağımlılık yok)
- Sistemde `arp` komutu (Windows, Linux, macOS)

## Çalıştırma

```bash
cd src
javac MacSpoofDetector.java
java MacSpoofDetector
```

Durdurmak için `Ctrl + C`.

## Sınırlamalar

- Yalnızca "IP için MAC değişti" durumunu algılar. Meşru DHCP/yeniden bağlanma değişiklikleri de yanlış alarm üretebilir.
- Uygulama yeniden başlatılınca önceki durum kaybolur (kalıcı depolama yok).
- Alarm yalnızca konsola yazılır.
- `findFirstDuplicateValue()` aynı MAC'in birden fazla IP'de görülmesini bulmak için yazılmıştır, ancak henüz alarm mantığına bağlı değildir.

## Yol Haritası

- [ ] Aynı MAC'in birden çok IP'de görülmesini (duplicate MAC) alarma bağla
- [ ] Alarmları dosyaya logla (zaman damgalı)
- [ ] Beyaz liste (güvenilen MAC'ler, ör. gateway) desteği
- [ ] Birim testleri (`parseArpLine` için örnek ARP çıktılarıyla)
- [ ] Yapılandırılabilir tarama aralığı (komut satırı argümanı)

## Teknolojiler

Java, `java.util` koleksiyonları, `Runtime.exec`, regex

## Not

Yalnızca kendi ağınızda ve eğitim/savunma amacıyla kullanın.
