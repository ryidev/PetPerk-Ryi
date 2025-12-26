# 🔐 Environment Configuration - PetPerks

## 📋 Daftar Variabel Environment

### 1. SUPABASE_URL
- **Deskripsi**: URL utama dari Supabase project Anda
- **Required**: ✅ Ya (Wajib)
- **Format**: `https://[project-id].supabase.co`
- **Contoh**: `https://vhmbkuhdlajlqkmvqbio.supabase.co`
- **Cara Mendapatkan**:
  1. Login ke https://supabase.com/dashboard
  2. Pilih project Anda
  3. Klik Settings (icon gear)
  4. Pilih tab "API"
  5. Copy nilai dari "Project URL"

### 2. SUPABASE_ANON_KEY
- **Deskripsi**: Public API key untuk akses dari client application
- **Required**: ✅ Ya (Wajib)
- **Format**: String panjang (JWT token format)
- **Contoh**: `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`
- **Cara Mendapatkan**:
  1. Login ke https://supabase.com/dashboard
  2. Pilih project Anda
  3. Settings > API
  4. Copy nilai dari "anon public" key
  5. ⚠️ **JANGAN gunakan "service_role" key!**

### 3. STORAGE_BUCKET_PRODUCTS
- **Deskripsi**: Nama bucket di Supabase Storage untuk menyimpan gambar produk
- **Required**: ❌ No (Optional)
- **Default**: `product-images`
- **Format**: String tanpa spasi
- **Contoh**: `product-images`, `products`, `pet-products`
- **Catatan**: Bucket ini harus dibuat terlebih dahulu di Supabase Dashboard > Storage

### 4. MAX_FILE_SIZE_MB
- **Deskripsi**: Maksimal ukuran file yang bisa diupload (dalam Megabytes)
- **Required**: ❌ No (Optional)
- **Default**: `10`
- **Format**: Integer (angka)
- **Contoh**: `5`, `10`, `20`
- **Catatan**: Sesuaikan dengan limit di Supabase Storage

### 5. API_TIMEOUT_SECONDS
- **Deskripsi**: Timeout untuk API request (dalam detik)
- **Required**: ❌ No (Optional)
- **Default**: `30`
- **Format**: Integer (angka)
- **Contoh**: `15`, `30`, `60`

### 6. APP_NAME
- **Deskripsi**: Nama aplikasi untuk display
- **Required**: ❌ No (Optional)
- **Default**: `PetPerks`
- **Format**: String
- **Contoh**: `PetPerks`, `Pet Store`, `My Pet Shop`

### 7. APP_ENV
- **Deskripsi**: Environment mode aplikasi
- **Required**: ❌ No (Optional)
- **Default**: `development`
- **Format**: String
- **Values**: `development`, `staging`, `production`
- **Kegunaan**: 
  - `development`: Untuk development lokal
  - `staging`: Untuk testing di staging server
  - `production`: Untuk production/live app

### 8. DEBUG_MODE
- **Deskripsi**: Enable/disable debug logging
- **Required**: ❌ No (Optional)
- **Default**: `true`
- **Format**: Boolean string
- **Values**: `true`, `false`
- **Catatan**: Set `false` untuk production

### 9. LOG_LEVEL
- **Deskripsi**: Level logging yang ditampilkan
- **Required**: ❌ No (Optional)
- **Default**: `debug`
- **Format**: String
- **Values**: `debug`, `info`, `warning`, `error`
- **Penjelasan**:
  - `debug`: Tampilkan semua log (termasuk detail)
  - `info`: Tampilkan info, warning, error
  - `warning`: Tampilkan warning dan error saja
  - `error`: Tampilkan error saja

### 10. ENABLE_CART
- **Deskripsi**: Enable/disable fitur shopping cart
- **Required**: ❌ No (Optional)
- **Default**: `true`
- **Format**: Boolean string
- **Values**: `true`, `false`

### 11. ENABLE_WISHLIST
- **Deskripsi**: Enable/disable fitur wishlist
- **Required**: ❌ No (Optional)
- **Default**: `true`
- **Format**: Boolean string
- **Values**: `true`, `false`

### 12. ENABLE_NOTIFICATIONS
- **Deskripsi**: Enable/disable push notifications
- **Required**: ❌ No (Optional)
- **Default**: `true`
- **Format**: Boolean string
- **Values**: `true`, `false`

### 13. ENABLE_ANALYTICS
- **Deskripsi**: Enable/disable analytics tracking
- **Required**: ❌ No (Optional)
- **Default**: `false`
- **Format**: Boolean string
- **Values**: `true`, `false`

---

## 🚀 Cara Setup (Konfigurasi di supabase_config.dart)

### Konfigurasi Saat Ini

File `lib/supabase_config.dart` sudah berisi konfigurasi hardcoded:

```dart
class SupabaseConfig {
  static const String supabaseUrl = 'https://vhmbkuhdlajlqkmvqbio.supabase.co';
  static const String supabaseAnonKey = 'sb_publishable_U0PBNyMyPXxhKFtmNZI1nw_dRYrRxUV';
}
```

### Nilai Variabel untuk Project Ini

```
SUPABASE_URL=https://vhmbkuhdlajlqkmvqbio.supabase.co
SUPABASE_ANON_KEY=sb_publishable_U0PBNyMyPXxhKFtmNZI1nw_dRYrRxUV
STORAGE_BUCKET_PRODUCTS=product-images
MAX_FILE_SIZE_MB=10
API_TIMEOUT_SECONDS=30
APP_NAME=PetPerks
APP_ENV=development
DEBUG_MODE=true
LOG_LEVEL=debug
ENABLE_CART=true
ENABLE_WISHLIST=true
ENABLE_NOTIFICATIONS=true
ENABLE_ANALYTICS=false
```

---

## 💻 Cara Menggunakan di Kode

### 1. Akses Langsung (Current Implementation)

```dart
import 'package:petperks/supabase_config.dart';

// Gunakan langsung
final url = SupabaseConfig.supabaseUrl;
final key = SupabaseConfig.supabaseAnonKey;

// Initialize Supabase
await Supabase.initialize(
  url: SupabaseConfig.supabaseUrl,
  anonKey: SupabaseConfig.supabaseAnonKey,
);
```

### 2. Di Services

```dart
class StorageService {
  final SupabaseClient _supabase = Supabase.instance.client;
  
  // Bucket name bisa dikonfigurasi
  final String bucketName = 'product-images'; // dari STORAGE_BUCKET_PRODUCTS
  
  // Max file size
  final int maxFileSizeMB = 10; // dari MAX_FILE_SIZE_MB
  final int maxFileSizeBytes = 10 * 1024 * 1024;
  
  Future<String> uploadImage(File imageFile) async {
    // Validasi ukuran file
    final fileSize = await imageFile.length();
    if (fileSize > maxFileSizeBytes) {
      throw Exception('File size exceeds ${maxFileSizeMB}MB limit');
    }
    
    // Upload ke storage
    await _supabase.storage.from(bucketName).upload(
      'products/${DateTime.now().millisecondsSinceEpoch}.jpg',
      imageFile,
    );
  }
}
```

### 3. Feature Flags

```dart
class AppFeatures {
  static const bool enableCart = true; // dari ENABLE_CART
  static const bool enableWishlist = true; // dari ENABLE_WISHLIST
  static const bool enableNotifications = true; // dari ENABLE_NOTIFICATIONS
}

// Gunakan di UI
Widget build(BuildContext context) {
  return Scaffold(
    body: Column(
      children: [
        if (AppFeatures.enableCart)
          IconButton(
            icon: Icon(Icons.shopping_cart),
            onPressed: () => Navigator.push(...),
          ),
        if (AppFeatures.enableWishlist)
          IconButton(
            icon: Icon(Icons.favorite),
            onPressed: () => Navigator.push(...),
          ),
      ],
    ),
  );
}
```

### 4. Debug Logging

```dart
class AppLogger {
  static const bool debugMode = true; // dari DEBUG_MODE
  static const String logLevel = 'debug'; // dari LOG_LEVEL
  
  static void log(String message, {String level = 'debug'}) {
    if (!debugMode) return;
    
    // Filter by log level
    final levels = ['debug', 'info', 'warning', 'error'];
    final currentIndex = levels.indexOf(logLevel);
    final messageIndex = levels.indexOf(level);
    
    if (messageIndex >= currentIndex) {
      print('[$level] $message');
    }
  }
}

// Usage
AppLogger.log('User logged in', level: 'info');
AppLogger.log('Debug data: $data', level: 'debug');
AppLogger.log('Warning: Token expired', level: 'warning');
```

---

## 🔒 Security Best Practices

### ✅ DO (Lakukan)

1. **Gunakan anon key, bukan service_role key**
   - ✅ `anon public` key aman untuk client
   - ❌ `service_role` key JANGAN digunakan di client app

2. **Implementasi Row Level Security (RLS)**
   - Protect data dengan RLS di Supabase
   - Policy untuk authenticated users
   - Public read untuk data yang memang public

3. **Validasi di Backend**
   - Jangan trust client input 100%
   - Validasi ulang di Supabase (RLS, Functions, Triggers)

4. **Hide Sensitive Logs di Production**
   ```dart
   if (APP_ENV == 'production') {
     DEBUG_MODE = false;
     LOG_LEVEL = 'error';
   }
   ```

### ❌ DON'T (Jangan)

1. ❌ JANGAN expose service_role key
2. ❌ JANGAN hardcode password atau secret keys
3. ❌ JANGAN log sensitive data (password, token, dll)
4. ❌ JANGAN disable RLS di production
5. ❌ JANGAN commit credentials ke Git (gunakan .gitignore)

---

## 📝 Catatan Penting

### Untuk Development
- `DEBUG_MODE=true` - Enable semua logging
- `LOG_LEVEL=debug` - Tampilkan detail log
- `APP_ENV=development` - Development mode

### Untuk Production
- `DEBUG_MODE=false` - Disable debug logging
- `LOG_LEVEL=error` - Hanya log error
- `APP_ENV=production` - Production mode
- `ENABLE_ANALYTICS=true` - Enable analytics

### Storage Configuration
- Bucket `product-images` harus dibuat di Supabase Storage
- RLS policies harus dikonfigurasi (run `rls_fix.sql`)
- Max file size disesuaikan dengan limit Supabase

### API Configuration
- Timeout 30 detik cukup untuk operasi normal
- Increase jika upload file besar
- Handle timeout error dengan graceful fallback

---

## 🔍 Troubleshooting

### Error: Supabase initialization failed
**Solusi**: 
- Cek `SUPABASE_URL` benar
- Cek `SUPABASE_ANON_KEY` benar
- Pastikan internet connected

### Error: StorageException 403
**Solusi**:
- Run SQL script `rls_fix.sql` di Supabase
- Pastikan bucket exists dan public
- Cek user authenticated

### Error: File too large
**Solusi**:
- Reduce file size sebelum upload
- Increase `MAX_FILE_SIZE_MB`
- Compress image before upload

### Error: Timeout
**Solusi**:
- Increase `API_TIMEOUT_SECONDS`
- Check internet connection
- Check Supabase status

---

## 📚 References

- [Supabase Documentation](https://supabase.com/docs)
- [Flutter Supabase Package](https://pub.dev/packages/supabase_flutter)
- [Row Level Security Guide](https://supabase.com/docs/guides/auth/row-level-security)

---

**Last Updated**: December 26, 2025  
**Project**: PetPerks Flutter App  
**Version**: 1.0.0
