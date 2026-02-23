# GOIT React HW-03 - Ogrenme Notlari

Bu dosya, odevi satir satir yazarken "hangi yontemi ne zaman kullaniyorum" sorusuna hizli cevap vermek icin hazirlandi.

## 1) Bilesen (Component) mimarisi
- Yontem: UI'yi kucuk parcalara bolmek (`App`, `ContactForm`, `SearchBox`, `ContactList`, `Contact`).
- Ne zaman kullanilir: Tek bir dosya buyuyup karmasiklasmaya basladiginda.
- Neden: Kod okunabilir olur, tekrar kullanilabilirlik artar.

## 2) `useState`
- Yontem: Degisecek veriyi state'te tutmak.
- Ne zaman kullanilir:
  - Listeye yeni kisi eklenecekse
  - Kisi silinecekse
  - Arama input degeri degisecekse
- Ornek:
```jsx
const [contacts, setContacts] = useState(initialContacts);
```

## 3) `props`
- Yontem: Veriyi parent'tan child'a gondermek.
- Ne zaman kullanilir: Cocuk bilesen bir veriyi gosterecek veya bir aksiyonu tetikleyecekse.
- Ornek:
```jsx
<ContactList contacts={contacts} />
```

## 4) Dizi listeleme (`map`)
- Yontem: Kisi dizisini ekrana kartlar halinde basmak.
- Ne zaman kullanilir: Dinamik listeler render edilirken.
- Kural: Her ogeye benzersiz `key` verilir (`id`).

## 5) Filtreleme (`filter`)
- Yontem: Arama metnine gore kisi listesini daraltmak.
- Ne zaman kullanilir: Kullanici arama kutusuna yazdikca.
- Kural: Buyuk/kucuk harfe duyarsiz karsilastirma:
```js
contact.name.toLowerCase().includes(searchText.toLowerCase())
```

## 6) Form yonetimi - Formik
- Yontem: Form state'i, submit ve hata durumlarini Formik ile yonetmek.
- Ne zaman kullanilir: Birden fazla input ve dogrulama kurali varsa.
- Neden: `onChange`, `onBlur`, `errors`, `touched` gibi islemler duzenli hale gelir.

## 7) Dogrulama - Yup
- Yontem: Form alan kurallarini schema ile tanimlamak.
- Ne zaman kullanilir: `name` ve `number` gibi alanlarin zorunlu/min-max kontrolunde.
- Ornek kurallar:
  - required
  - min(3)
  - max(50)

## 8) Benzersiz kimlik - `nanoid`
- Yontem: Yeni kisi eklerken otomatik `id` uretmek.
- Ne zaman kullanilir: Backend/veritabani yokken frontend'de benzersiz id gerektiginde.

## 9) Silme islemi
- Yontem: `setContacts(prev => prev.filter(...))`
- Ne zaman kullanilir: Delete butonuna basilinca listeden tek kaydi cikarmak.
- Ornek:
```js
setContacts(prev => prev.filter(contact => contact.id !== contactId));
```

## 10) Kalicilik - `localStorage` + `useEffect`
- Yontem:
  - Uygulama acilinca localStorage'dan oku
  - `contacts` degistikce localStorage'a yaz
- Ne zaman kullanilir: Sayfa yenilenince verinin kaybolmamasi istendiginde.

## 11) CSS Modules
- Yontem: Her bilesenin kendi `.module.css` dosyasi olur.
- Ne zaman kullanilir: Stil cakismasini engellemek istendiginde.
- Ornek:
```jsx
import css from './ContactList.module.css';
<div className={css.list}>...</div>
```

## 12) `export default`
- Yontem: Her bileseni varsayilan disa aktarma ile vermek.
- Ne zaman kullanilir: Bu odevin zorunlu kurali.
- Ornek:
```jsx
export default function ContactList() {
  ...
}
```

## 13) Adim adim gelistirme stratejisi (onerilen)
1. Iskelet bilesenleri kur.
2. `contacts` state'i ile listeyi ekrana bas.
3. `SearchBox` ile filtreyi calistir.
4. `ContactForm` + Formik/Yup ile eklemeyi calistir.
5. Delete butonu ile silmeyi ekle.
6. localStorage ile kalici hale getir.

## 14) Sik yapilan hatalar kontrol listesi
- `useState` import edilmeyi unutmak.
- Import path'inde dosya adini eksik yazmak.
- Listede `key` vermemek.
- Input'u uncontrolled birakmak.
- Ayni kisiyi tekrar eklemeyi engellememek (ileride ekleyebiliriz).

## 15) Kisa ezber
- Degisen veri -> `useState`
- Parent'tan child'a veri -> `props`
- Liste basma -> `map`
- Arama -> `filter`
- Form -> `Formik`
- Dogrulama -> `Yup`
- Benzersiz id -> `nanoid`
- Kalicilik -> `localStorage + useEffect`

## 16) Adim 1 Kontrolu - Bizden ne istendi, biz ne yaptik?

### Odevde istenen (Adim 1)
- `App` icinde kisileri tutan bir state olmali.
- Baslangicta test verisi (id, name, number) olmali.
- `ContactList` ve `Contact` bilesenleri olusturulmali.
- Kisi listesi `ContactList` ile gosterilmeli.
- Gerekli `props` parent'tan child'a aktarilmali.

### Bizim yaptigimiz
- `App.jsx` icinde `initialContacts` dizisi olusturduk.
- `useState` ile `contacts` state'i tanimladik.
- `contacts` verisini `ContactList` bilesenine prop olarak gonderdik.
- `ContactList` icinde `map` ile listeyi render ettik ve `key={id}` kullandik.
- `Contact` bilesenini ayri tuttuk; tek bir kisi kartinin icerigini o gosteriyor.
- Tum bilesenleri `export default` ile disa aktardik.

### Neden boyle yaptik?
- `App`: verinin kaynagi (single source of truth).
- `ContactList`: listeyi gezer (`map`) ve yapisal listeyi kurar.
- `Contact`: sadece tek kaydin UI'ini gosterir.
- Bu ayirim, kodu okunur ve bakimi kolay yapar.

### Adim 1 bitti mi?
- Evet. Mevcut kod yapisi Adim 1 gereksinimlerini karsiliyor.
