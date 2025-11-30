# 📱 Cryptocurrency Tracker

Aplikasi mobile untuk memantau harga cryptocurrency secara real-time menggunakan Ionic Framework + Vue.js

![Ionic](https://img.shields.io/badge/Ionic-3880FF?style=for-the-badge&logo=ionic&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)

## ✨ Fitur

- ✅ **Data Real-time** - Menampilkan 10 cryptocurrency teratas
- ✅ **Responsive Design** - Optimized untuk mobile devices
- ✅ **Pull to Refresh** - Update data dengan sekali tarik
- ✅ **Error Handling** - Graceful error handling dan retry mechanism
- ✅ **Clean UI** - Interface yang modern dan mudah dibaca

## 📊 Data yang Ditampilkan

- 🔢 **Rank** - Peringkat cryptocurrency
- 📛 **Name** - Nama lengkap cryptocurrency
- 🔤 **Symbol** - Simbol ticker (BTC, ETH, dll)
- 💰 **Price USD** - Harga dalam US Dollar

## 🚀 Quick Start

### Prerequisites

- Node.js 16+ 
- npm atau yarn
- Ionic CLI

### Installation

```bash
# Clone repository
git clone https://github.com/Fira-workspace/CryptoApp_tugas3_msim4401.git
cd crypto-app

# Install dependencies
npm install

# Jalankan development server
ionic serve
```

Aplikasi akan terbuka di `http://localhost:8100`

## 🏗️ Struktur Proyek

```
src/
├── views/
│   └── Home.vue              # Halaman utama
├── components/
│   ├── CryptoList.vue        # Container list cryptocurrency
│   └── CryptoItem.vue        # Item individual cryptocurrency
├── App.vue                   # Root component
└── main.ts                   # Entry point
```

## 🔧 Teknologi yang Digunakan

- **Framework**: Ionic Vue
- **Language**: TypeScript
- **HTTP Client**: Axios
- **API**: CoinLore Cryptocurrency API
- **Icons**: IonIcons
- **Styling**: CSS3 dengan CSS Custom Properties

## 🌐 API Endpoint

```javascript
// Sumber data cryptocurrency
https://api.coinlore.net/api/tickers/
```

Response format:
```json
{
  "data": [
    {
      "id": "1",
      "symbol": "BTC",
      "name": "Bitcoin",
      "rank": 1,
      "price_usd": "27604.54"
    }
  ]
}
```

## 🐛 Troubleshooting

### Common Issues

```bash
# Error: Port already in use
ionic serve --port 8101

# Error: Module not found
npm install
rm -rf node_modules package-lock.json
npm install

# Error: Ionic command not found
npm install -g @ionic/cli
```

## 📄 License

MIT License - for learning purposes.

## 👥 Contributor

Dibuat untuk memenuhi tugas 3 **Pemrograman Berbasis Piranti Bergerak (MSIM4401)**

**Nama:** Musfirotus Sa'adah
**NIM:** 043077039
**Universitas:** Universitas Terbuka

## 📞 Discussion

- Email: musfirotus@gmail.com
- LinkedIn: https://www.linkedin.com/in/musfirotus/

*Last updated: ${new Date().toLocaleDateString('id-ID')}*