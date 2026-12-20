# Prediksi Hasil Pertandingan Tenis ATP dengan Heterogeneous Graph Neural Network

## Proyek Graf Sains Data - S1 Sains Data, Universitas Negeri Surabaya (Kelas 2024-B), Kelompok 7.

Anggota:

Audy Alycia 24031554179
Hana Maftuha	24031554066
Nia Ayu Agustin	24031554081
Siti Aisyah Febriyanti	24031554158

## Tentang proyek

Proyek ini memprediksi pemenang pertandingan tenis ATP dengan Graph Neural Network (Heterogeneous GraphSAGE), memakai pendekatan Link Prediction (apakah pemain A mengalahkan pemain B?). Tujuan utamanya menguji apakah hubungan antara pemain, turnamen, dan negara dalam bentuk graf membantu dibanding metode yang hanya memakai peringkat (ranking ATP, Elo, Logistic Regression).

## Dataset
Sumber: hasil pertandingan ATP karya Jeff Sackmann / Tennis Abstract (lisensi CC BY-NC-SA 4.0), diambil dari mirror HuggingFace Aneeshers/tennis-sackmann-archive (folder atp/). https://huggingface.co/datasets/Aneeshers/tennis-sackmann-archive

Isi: 2015-2025, 30.616 pertandingan, 50 kolom, 1.273 pemain.
Data tidak disimpan di repositori ini; notebook mengunduhnya otomatis.

Pembagian kronologis 70:15:15 (per turnamen): training 21.422 laga (Jan 2015 - Okt 2022), validation 4.594, testing 4.600 (Mei 2024 - Des 2025).
Graf dan model

Graf heterogen: 3 jenis simpul (1.273 pemain, 1.451 turnamen, 104 negara) dan 6 jenis relasi (beat, lost_to, played_in, hosted, from, has).

Model: pra-proses Linear 64 dimensi -> 2 lapis HeteroConv(SAGEConv) (dropout 0,2, skip connection) -> decoder MLP (199 -> 64 -> 1) yang juga memakai 7 fitur ranking saat pertandingan.

Pelatihan: 300 epoch, Adam (lr 0,001), 3 random seed; 30% laga training disembunyikan dari graf tiap epoch untuk mencegah kebocoran label.
Hasil (data testing, 4.600 laga)

## Metode	Accuracy	ROC-AUC
Aturan ranking ATP	0,636	0,688
Logistic Regression	0,640	0,692
Elo	0,638	0,698
GNN heterogen + ranking (usulan)	0,631 ± 0,001	0,686 ± 0,001
MLP tanpa graf + ranking (ablation)	0,634 ± 0,001	0,682 ± 0,001
GNN heterogen tanpa ranking saat match	0,619 ± 0,001	0,661 ± 0,000

## Temuan utama

GNN setara dengan metode konvensional (selisih Accuracy terhadap ranking ATP -0,004; interval kepercayaan 95% [-0,015; 0,006] mencakup nol).
Ranking adalah sinyal utama; struktur graf belum terbukti memberi nilai tambah.
Prediksi paling sulit pada laga yang seimbang dan saat pemain berperingkat lebih rendah menang.
