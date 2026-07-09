# nextgenai
Hybrid Next-Gen Reinforcement Learning EA Architecture
Hybrid Next-Gen Reinforcement Learning EA
Arsitektur Expert Advisor (EA) ini menggunakan pendekatan Hybrid Reinforcement Learning (RL) generasi terbaru yang menggabungkan pembelajaran mesin adaptif dengan manajemen risiko kuantitatif untuk perdagangan otomatis di platform MetaTrader
.
🚀 Fitur Utama
Arsitektur ini terdiri dari beberapa komponen cerdas yang bekerja secara sinkron:
1. RL Agent Meta (Otak AI)
Menggunakan algoritma TD-Learning dengan Linear Approximation untuk memproses hingga 20 fitur pasar
.
DecideAction: Menentukan aksi (Buy/Sell/Hold) menggunakan strategi epsilon-greedy untuk keseimbangan antara eksplorasi dan eksploitasi
.
UpdatePolicy: Memperbarui bobot internal secara real-time berdasarkan reward yang diterima dari pasar
.
2. Prioritized Replay Buffer
Sistem memori cerdas yang menyimpan transisi perdagangan (state, action, reward)
.
Prioritas TD-Error: Berbeda dengan buffer biasa, sistem ini memprioritaskan pembelajaran ulang pada kejadian-kejadian yang memiliki tingkat kesalahan prediksi (TD-error) tinggi untuk mempercepat konvergensi model
.
3. Supervisor Agent (Dynamic Gating)
Berfungsi sebagai filter lapisan kedua yang mengatur bobot keputusan berdasarkan volatilitas pasar
.
Dapat menonaktifkan input dari timeframe rendah (seperti M1 atau M5) jika volatilitas melebihi ambang batas tertentu untuk menghindari sinyal palsu
.
4. Controller Agent (Adaptive Risk)
Manajemen modal otomatis yang menggunakan Modified Kelly Criterion
.
Menghitung ukuran lot secara dinamis berdasarkan win rate dan rasio Profit/Loss (PL Ratio)
.
Menjaga risiko tetap berada dalam batas aman (misalnya antara 0.2% hingga 2% dari ekuitas)
.
5. Explainable Layer (Audit)
Memberikan transparansi pada setiap keputusan AI
.
Mencatat alasan di balik setiap eksekusi perdagangan ke dalam file audit.csv, termasuk tingkat risiko yang digunakan pada saat itu
.
🛠️ Alur Kerja (Workflow)
Observasi: Sistem mengekstrak fitur pasar pada setiap tick
.
Keputusan: RL Agent menentukan aksi, yang kemudian divalidasi oleh Supervisor Agent berdasarkan kondisi volatilitas
.
Manajemen Risiko: Controller Agent menghitung ukuran lot yang optimal
.
Eksekusi & Pembelajaran:
Setelah posisi dibuka, sistem menghitung reward dan memperbarui kebijakan AI
.
Transisi disimpan ke dalam Replay Buffer
.
Offline Learning: Saat pasar sedang tenang (Quiet Market), sistem mengambil sampel dari Replay Buffer untuk melakukan pelatihan ulang guna memperkuat strategi
.
📁 Struktur File
CRLAgentMeta: Implementasi logika Reinforcement Learning
.
CReplayBuffer: Manajemen memori dan prioritas pembelajaran
.
CSupervisorAgent: Logika penggabungan aksi dan filter volatilitas
.
CControllerAgent: Kalkulasi lot dan manajemen risiko Kelly
.
CExplainableLayer: Sistem pencatatan audit keputusan
.
⚠️ Catatan Penting
Sistem ini dirancang untuk dijalankan pada platform yang mendukung MQL5 dengan akses ke fungsi perdagangan (CTrade)
. Pastikan fitur pencatatan file diaktifkan agar lapisan audibilitas dapat berfungsi dengan baik
.
Catatan: README ini disusun berdasarkan dokumentasi teknis dalam kode sumber. Pastikan untuk melakukan backtesting yang memadai sebelum menggunakan arsitektur ini di akun riil.
