# AMAA Work

AMAA Work ialah workspace dan set arahan untuk membantu Cikgu Fathur menguruskan Meta Ads melalui Meta Ads MCP.

Projek ini direka khusus untuk digunakan bersama **ChatGPT Work**, termasuk workflow berperingkat, pengurusan fail campaign, penjanaan aset iklan, upload aset, dan setup Meta Ads.

## Cara guna

1. Buka workspace ini dalam ChatGPT Work.
2. Berikan prompt seperti:

   ```text
   setup campaign ni <URL landing page>
   ```

3. AMAA akan mengkaji landing page dan menyediakan `ad-copy.md`.
4. Semak atau edit Ads Copy terus dalam chat.
5. Berikan arahan `teruskan` atau `approve` untuk generate poster, upload aset, dan menyediakan Meta Ads.
6. Berikan pengesahan akhir sebelum Meta Ads diterbitkan atau diaktifkan secara online.

## Campaign flags

Jumlah iklan dan bajet ditetapkan dalam `AGENTS.md`:

```yaml
NUMBER_OF_ADS_PER_CAMPAIGN: 5
ADS_PER_AD_SET: 1
AD_SET_BUDGET_PER_DAY: "RM5"
```

Ubah `NUMBER_OF_ADS_PER_CAMPAIGN` untuk menukar jumlah ad copy, ad set, iklan, dan poster yang diperlukan.

## Struktur campaign

Setiap campaign disimpan dalam folder berasingan di bawah `campaigns/` dan lazimnya mengandungi:

```text
campaigns/
└── nama-campaign/
    ├── campaign-brief.md
    ├── landing-page.md
    ├── meta-ads-proposal.md
    ├── ad-copy.md
    ├── assets/
    └── upload-urls.md
```

URL yang sama tetap menghasilkan folder dan Meta campaign baharu. Folder campaign lama tidak digunakan semula.

## YOLO mode

Tambahkan `YOLO` dalam prompt untuk melangkau pengesahan pertengahan. Pengesahan akhir masih wajib sebelum Meta Ads diterbitkan atau mula berjalan secara online.

## Upload aset

AMAA mengutamakan direct upload ke satu ChatGPT Site bagi setiap akaun ChatGPT. Jika site tidak tersedia, Litterbox digunakan sebagai fallback dengan lifetime 1 jam.

