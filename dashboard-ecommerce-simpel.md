# Dashboard E-Commerce Simpel

Panduan dan kode starter untuk dashboard toko online sederhana dalam satu file HTML. Tanpa framework dan tanpa instalasi, cukup buka di browser.

## 1\. Isi Dashboard

| Bagian | Fungsi |
| :---- | :---- |
| Kartu ringkasan | Omzet, jumlah pesanan, pengunjung, konversi |
| Grafik tren | Omzet harian selama 7 hari terakhir |
| Produk terlaris | 5 produk dengan penjualan tertinggi |
| Status pesanan | Jumlah pesanan baru, dikemas, dikirim, selesai |
| Pesanan terbaru | Tabel 5 pesanan terakhir |
| Stok menipis | Daftar produk yang hampir habis |

## 2\. Tata Letak

```
┌────────────────────────────────────────────┐
│ Dashboard Toko                    [tanggal]│
├──────────┬──────────┬──────────┬───────────┤
│  Omzet   │ Pesanan  │Pengunjung│ Konversi  │
├──────────┴──────────┼──────────┴───────────┤
│ Tren Omzet 7 Hari   │ Produk Terlaris      │
├─────────────────────┼──────────────────────┤
│ Status Pesanan      │ Stok Menipis         │
├─────────────────────┴──────────────────────┤
│ Pesanan Terbaru                            │
└────────────────────────────────────────────┘
```

## 3\. Kode Starter

Simpan sebagai `index.html`, lalu buka di browser.

```html
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Dashboard Toko</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
<style>
  :root {
    --bg: #f5f6f8; --card: #ffffff; --text: #1c1e21; --muted: #6b7280;
    --accent: #2563eb; --border: #e5e7eb; --up: #16a34a; --down: #dc2626;
    --warn-bg: #fef3c7; --warn-text: #92400e;
    --ok-bg: #dcfce7; --ok-text: #166534;
    --info-bg: #dbeafe; --info-text: #1e40af;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #0f1115; --card: #1a1d23; --text: #e8eaed; --muted: #9aa0a6;
      --accent: #60a5fa; --border: #2a2e36;
      --warn-bg: #3b2f0b; --warn-text: #fcd34d;
      --ok-bg: #12301c; --ok-text: #86efac;
      --info-bg: #14264a; --info-text: #93c5fd;
    }
  }
  * { box-sizing: border-box; }
  body { margin: 0; padding: 24px; background: var(--bg); color: var(--text);
         font-family: system-ui, sans-serif; }
  header { display: flex; justify-content: space-between; align-items: baseline;
           flex-wrap: wrap; gap: 8px; margin-bottom: 20px; }
  h1 { margin: 0; font-size: 1.5rem; }
  .tanggal { color: var(--muted); font-size: .9rem; }
  .grid { display: grid; gap: 16px; margin-bottom: 16px; }
  .kpi-grid { grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); }
  .dua-kolom { grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); }
  .card { background: var(--card); border: 1px solid var(--border);
          border-radius: 12px; padding: 16px; }
  .kpi .label { color: var(--muted); font-size: .85rem; }
  .kpi .nilai { font-size: 1.6rem; font-weight: 600; margin: 4px 0; }
  .naik { color: var(--up); } .turun { color: var(--down); }
  h2 { font-size: 1rem; margin: 0 0 12px; }
  .tabel-wrap { overflow-x: auto; }
  table { width: 100%; border-collapse: collapse; font-size: .9rem; }
  th, td { text-align: left; padding: 10px 8px; border-bottom: 1px solid var(--border); }
  th { color: var(--muted); font-weight: 500; }
  .badge { padding: 2px 10px; border-radius: 999px; font-size: .78rem; white-space: nowrap; }
  .Baru, .Dikemas { background: var(--warn-bg); color: var(--warn-text); }
  .Dikirim { background: var(--info-bg); color: var(--info-text); }
  .Selesai { background: var(--ok-bg); color: var(--ok-text); }
  .stok-item { display: flex; justify-content: space-between; padding: 8px 0;
               border-bottom: 1px solid var(--border); font-size: .9rem; }
  .stok-item:last-child { border-bottom: none; }
  .sisa { color: var(--down); font-weight: 600; }
</style>
</head>
<body>
  <header>
    <h1>Dashboard Toko</h1>
    <span class="tanggal" id="tanggal"></span>
  </header>

  <section class="grid kpi-grid" id="kpi"></section>

  <section class="grid dua-kolom">
    <div class="card"><h2>Omzet 7 Hari Terakhir (ribu Rp)</h2><canvas id="chartOmzet"></canvas></div>
    <div class="card"><h2>Produk Terlaris (terjual)</h2><canvas id="chartProduk"></canvas></div>
  </section>

  <section class="grid dua-kolom">
    <div class="card"><h2>Status Pesanan</h2><canvas id="chartStatus"></canvas></div>
    <div class="card"><h2>Stok Menipis</h2><div id="stok"></div></div>
  </section>

  <section class="card">
    <h2>Pesanan Terbaru</h2>
    <div class="tabel-wrap">
      <table>
        <thead><tr><th>No. Pesanan</th><th>Pelanggan</th><th>Total</th><th>Status</th></tr></thead>
        <tbody id="tabel"></tbody>
      </table>
    </div>
  </section>

<script>
  // ====== GANTI DATA DI SINI ======
  const data = {
    kpi: [
      { label: "Omzet Hari Ini", nilai: "Rp 4,8 jt", perubahan: "+12%" },
      { label: "Pesanan", nilai: "86", perubahan: "+5%" },
      { label: "Pengunjung", nilai: "1.920", perubahan: "+9%" },
      { label: "Konversi", nilai: "4,5%", perubahan: "-0,3%" },
    ],
    hari: ["Sen", "Sel", "Rab", "Kam", "Jum", "Sab", "Min"],
    omzet: [3200, 3800, 3500, 4400, 4700, 5200, 4800],
    produk: { nama: ["Kaos Polos", "Tas Ransel", "Sepatu Sneakers", "Topi", "Dompet"],
              terjual: [120, 95, 80, 64, 41] },
    status: { label: ["Baru", "Dikemas", "Dikirim", "Selesai"], jumlah: [14, 22, 18, 32] },
    stok: [
      { nama: "Sepatu Sneakers 42", sisa: 3 },
      { nama: "Kaos Polos Hitam M", sisa: 5 },
      { nama: "Topi Baseball", sisa: 6 },
    ],
    pesanan: [
      { id: "ORD-1041", nama: "Budi Santoso", total: 250000, status: "Baru" },
      { id: "ORD-1040", nama: "Sari Dewi", total: 89000, status: "Dikemas" },
      { id: "ORD-1039", nama: "Andi Wijaya", total: 435000, status: "Dikirim" },
      { id: "ORD-1038", nama: "Rina Putri", total: 150000, status: "Selesai" },
      { id: "ORD-1037", nama: "Dimas Pratama", total: 320000, status: "Selesai" },
    ],
  };
  // ================================

  document.getElementById("tanggal").textContent =
    new Date().toLocaleDateString("id-ID", { dateStyle: "full" });

  document.getElementById("kpi").innerHTML = data.kpi.map(k => `
    <div class="card kpi">
      <div class="label">${k.label}</div>
      <div class="nilai">${k.nilai}</div>
      <div class="${k.perubahan.startsWith("-") ? "turun" : "naik"}">${k.perubahan} dari kemarin</div>
    </div>`).join("");

  document.getElementById("stok").innerHTML = data.stok.map(s => `
    <div class="stok-item"><span>${s.nama}</span><span class="sisa">Sisa ${s.sisa}</span></div>`).join("");

  document.getElementById("tabel").innerHTML = data.pesanan.map(p => `
    <tr><td>${p.id}</td><td>${p.nama}</td>
        <td>Rp ${p.total.toLocaleString("id-ID")}</td>
        <td><span class="badge ${p.status}">${p.status}</span></td></tr>`).join("");

  const aksen = getComputedStyle(document.documentElement).getPropertyValue("--accent").trim();
  const tanpaLegenda = { plugins: { legend: { display: false } } };

  new Chart(document.getElementById("chartOmzet"), {
    type: "line",
    data: { labels: data.hari,
            datasets: [{ data: data.omzet, borderColor: aksen, tension: .3 }] },
    options: tanpaLegenda,
  });

  new Chart(document.getElementById("chartProduk"), {
    type: "bar",
    data: { labels: data.produk.nama,
            datasets: [{ data: data.produk.terjual, backgroundColor: aksen }] },
    options: { ...tanpaLegenda, indexAxis: "y" },
  });

  new Chart(document.getElementById("chartStatus"), {
    type: "doughnut",
    data: { labels: data.status.label,
            datasets: [{ data: data.status.jumlah,
                         backgroundColor: ["#f59e0b", "#fb923c", "#3b82f6", "#22c55e"] }] },
    options: { plugins: { legend: { position: "bottom" } } },
  });
</script>
</body>
</html>
```

## 4\. Cara Menggunakan

1. Salin kode di atas ke file `index.html`.  
2. Buka dengan browser (klik dua kali).  
3. Ubah isi objek `data` di bagian `GANTI DATA DI SINI` dengan data toko Anda.

## 5\. Pengembangan Lanjutan

- Ambil data dari file CSV atau API toko (Shopee, Tokopedia, WooCommerce, Shopify) memakai `fetch()`  
- Tambah filter periode (hari ini, 7 hari, 30 hari)  
- Tambah kartu margin keuntungan dan biaya iklan  
- Tambah tombol ekspor ke CSV  
- Tambah login bila berisi data pelanggan

## 6\. Prompt untuk Meminta Claude Memodifikasi

> Ubah dashboard e-commerce di atas. Data saya berasal dari \[sumber data, misalnya file CSV Shopee\]. Tambahkan \[fitur yang diinginkan\] dan gunakan warna utama \[warna\].