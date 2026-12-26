# Üniversite Sınav Planlama Sistemi

Dersleri uygun gün, saat ve dersliğe otomatik yerleştiren masaüstü uygulaması. **Python**, **Tkinter** ve **MySQL** ile yazıldı.

## Otomatik planlama

Planlama, açgözlü (greedy) bir algoritmayla çalışır. Öğrenci sayısı en fazla olan dersten başlar ve her ders için şunları kontrol eder:

- Öğretim üyesi o saatte müsait mi, özel bir durumu veya başka sınavı var mı?
- Dersi alan bir öğrencinin aynı saatte başka sınavı var mı?
- Boş ve kapasitesi yeterli bir derslik var mı?

Yeterli dersliklerden en küçüğünü seçer. Tek derslik yetmezse sınavı birden fazla dersliğe böler. Yerleştiremediği dersin nedenini de bildirir.

Kod: [`planlama_service.py`](unisinavsistemi/services/planlama_service.py)

## Roller

Yönetici, bölüm yetkilisi, öğretim üyesi ve öğrenci için ayrı ekranlar bulunur.

## Çalıştırma

```bash
pip install mysql-connector-python
cd unisinavsistemi
python main.py
```

`config.py` içindeki MySQL bilgilerini kendine göre değiştir.

## Not

Veritabanı şeması repoda yok. Çalıştırmak için `sinav_sistemi` veritabanındaki tabloların ayrıca oluşturulması gerekir.
