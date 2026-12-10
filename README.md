# Jam Condensed Widget

Widget jam Android bergaya lock screen iOS: angka tinggi, sempit, dan tebal, dengan tanggal kecil di atasnya.

## Struktur
- `JamWidgetProvider.java` : provider widget (ketuk widget membuka aplikasi Jam)
- `res/layout/widget_jam.xml` : tampilan (dua `TextClock`, update otomatis tiap menit)
- `res/xml/jam_widget_info.xml` : ukuran widget (4x2, bisa di-resize)

## Ubah tampilan
Di `widget_jam.xml`:
- Ukuran jam: `android:textSize="96sp"`
- Warna: `android:textColor` (ganti ke `#000000` untuk jam hitam seperti referensi)
- Format tanggal: `format24Hour="EEEE, MMM d"`

## Pakai font lebih sempit (opsional)
Font bawaan `sans-serif-condensed` sudah sempit, tapi belum setinggi referensi.
Untuk hasil lebih mirip:
1. Unduh **Bebas Neue** atau **Anton** (.ttf) dari Google Fonts.
2. Taruh di `app/src/main/res/font/bebas_neue.ttf` (huruf kecil dan underscore saja).
3. Ganti `android:fontFamily="sans-serif-condensed"` pada jam menjadi `android:fontFamily="@font/bebas_neue"`.

## Build
```
gradle assembleDebug
```
APK ada di `app/build/outputs/apk/debug/`.
