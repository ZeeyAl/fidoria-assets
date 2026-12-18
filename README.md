# Fidoria Assets

Aset resmi game **Fidoria Online RPG** (https://fidoria-onlofyu.ai.studio/).
Game memuat aset dari repo ini lewat
`https://raw.githubusercontent.com/ZeeyAl/fidoria-assets/main/<path>`,
dengan setiap segmen path di-encode otomatis oleh `assetUrl()` di kode game.

## Struktur folder

| Folder | Isi |
| --- | --- |
| `Animals/` | Sprite hewan desa |
| `Buildings/` | Sprite bangunan (sedang diganti set pixel baru) |
| `Character/` | Sprite karakter, kostum, rambut |
| `Effects/` | Efek visual |
| `Enemies/` | Sprite monster (`Enemies/Enemy mobs/...`) |
| `gold-shop/` | Aset Gold Shop: badge, premium mounts/skins, UI |
| `Interiors/` | Interior bangunan (`Interiors/Interior/...`) |
| `Item/` | Ikon item dan perlengkapan |
| `Music/` | Backsound (Whimsical Fantasy Haven, Whispering Forest) |
| `Outdoor-decoration/` | Dekorasi luar ruangan |
| `Player/` | Aset pemain, termasuk `Player/Wings/...` |
| `Skills/` | Ikon skill |
| `tiles/` | Terrain tiles top-down (lihat `tiles/README.md`) |
| `ui-uhd/` | UI layar login (`ui-uhd/login-ui/...`) |
| `Whispering-Forest/` | Aset Whispering Forest |

## Aturan penamaan

- Folder baru memakai huruf kecil kebab-case, tanpa spasi dan tanpa simbol
  seperti `&`, supaya URL aset bersih dan tidak rawan encoding.
- Folder lama yang masih berhuruf kapital dipertahankan selama kode game
  masih merujuknya; rename dilakukan bertahap bersama update referensi
  di proyek AI Studio.
- Jangan menghapus folder sebelum memastikan path-nya tidak dirujuk kode
  game (cari string path-nya di AI Studio, Search in files).
