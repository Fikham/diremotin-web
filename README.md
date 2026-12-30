# Diremotin Web

Situs diremotin.com (landing statis + rewrite /umkm ke form Klinik UMKM).
Deploy Vercel project `diremotin`, domain diremotin.com.

## Isi
- `index.html` landing, logo SVG resmi, font Archivo lokal, og image
- `vercel.json` redirect /pesan -> /umkm, rewrite form, header hardening + CSP
  (hash CSP wajib dihitung ulang bila script inline index.html diubah)

## Catatan
- Halaman invoice berkode pelanggan TIDAK masuk repo ini (direct-sharing only),
  rewrite invoice ditambahkan saat deploy dari salinan privat.
- Form /umkm backend di project Vercel terpisah.
