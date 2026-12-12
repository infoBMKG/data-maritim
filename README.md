# Data Cuaca Maritim Terbuka BMKG

Data Cuaca Maritim Terbuka BMKG telah tersedia di portal https://www.bmkg.go.id/data/maritim dengan format JSON. Berikut kode baris pemrograman PHP yang digunakan dalam mengolah data cuaca maritim wilayah perairan tersebut.

Daftar kode wilayah perairan dapat dilihat di https://www.bmkg.go.id/publik/maritim. Contoh di bawah menggunakan Teluk Jakarta dengan kode `P.J.03`.

## Mengolah Data JSON Cuaca Maritim

#### Kode Baris PHP untuk Mengolah Data `cuaca-maritim.php`

```php
<?php
// Get API URL
$api_url = "https://www.bmkg.go.id/publik/maritim/P.J.03";
$response_body = @file_get_contents($api_url);

// Check if fail
if ($response_body === false) {
    die("ERROR: Gagal mengambil data.");
}

// Decode String JSON
$data = json_decode($response_body, true);

if ($data === null && json_last_error() !== JSON_ERROR_NONE) {
    die(
        "ERROR: Data bukan format JSON yang valid. " .
            htmlspecialchars(json_last_error_msg())
    );
}

// Set header
header("Content-Type: text/html; charset=utf-8");
?>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cuaca Maritim BMKG</title>
    <style>
        body { font-family: sans-serif; line-height: 1.5; padding: 15px; }
        h2, h3, h4 { margin-top: 1.5em; margin-bottom: 0.5em; }
        ul { list-style: none; padding-left: 0; }
        li { margin-bottom: 0.5em; border-bottom: 1px solid #eee; padding-bottom: 0.5em; }
        pre { background-color: #f4f4f4; padding: 10px; border: 1px solid #ddd; overflow-x: auto; }
    </style>
</head>
<body>

<h1>Cuaca Maritim BMKG</h1>

<?php
// Sea area
if (isset($data["code"]) && isset($data["name"])) {
    echo "<h2>Wilayah Perairan: " . htmlspecialchars($data["name"]) . "</h2>";
    echo "<p>";
    echo "Kode: " . htmlspecialchars($data["code"]) . "<br>";
    echo "Waktu Produksi (UTC): " .
        htmlspecialchars($data["issued"] ?? "N/A") .
        "<br>";
    echo "Berlaku (UTC): " .
        htmlspecialchars($data["valid_from"] ?? "N/A") .
        " s.d. " .
        htmlspecialchars($data["valid_to"] ?? "N/A") .
        "<br>";
    echo "Zona Waktu: " .
        htmlspecialchars($data["time_zone"] ?? "N/A") .
        "<br>";
    echo "</p>";
} else {
    echo "<h2>Wilayah Perairan Tidak Ditemukan</h2>";
}

// Maritime forecast data, every 3 hours for 3 days
echo "<h3>Detail Prakiraan Cuaca Maritim:</h3>";
if (isset($data["forecast"]) && is_array($data["forecast"])) {
    // Group by local date
    $prakiraan_per_hari = [];
    foreach ($data["forecast"] as $prakiraan) {
        $tanggal = isset($prakiraan["local_datetime"])
            ? substr($prakiraan["local_datetime"], 0, 10)
            : "N/A";
        $prakiraan_per_hari[$tanggal][] = $prakiraan;
    }

    foreach (
        array_values($prakiraan_per_hari)
        as $index_hari => $prakiraan_harian
    ) {
        echo "<h4>Hari ke-" . ($index_hari + 1) . "</h4>";
        echo "<ul>";
        foreach ($prakiraan_harian as $prakiraan) {
            $waktu_lokal = isset($prakiraan["local_datetime"])
                ? htmlspecialchars($prakiraan["local_datetime"])
                : "N/A";
            $cuaca = isset($prakiraan["weather"])
                ? htmlspecialchars($prakiraan["weather"])
                : "N/A";
            $suhu = isset($prakiraan["temp_avg"])
                ? htmlspecialchars($prakiraan["temp_avg"])
                : "N/A";
            $kelembapan = isset($prakiraan["rh_avg"])
                ? htmlspecialchars($prakiraan["rh_avg"])
                : "N/A";
            $kec_angin = isset($prakiraan["wind_speed"])
                ? htmlspecialchars($prakiraan["wind_speed"])
                : "N/A";
            $hembusan_angin = isset($prakiraan["wind_gust"])
                ? htmlspecialchars($prakiraan["wind_gust"])
                : "N/A";
            $arah_angin = isset($prakiraan["wind_from"])
                ? htmlspecialchars($prakiraan["wind_from"])
                : "N/A";
            $tinggi_gelombang = isset($prakiraan["wave_height"])
                ? htmlspecialchars($prakiraan["wave_height"])
                : "N/A";
            $kategori_gelombang = isset($prakiraan["wave_cat"])
                ? htmlspecialchars($prakiraan["wave_cat"])
                : "N/A";
            $kec_arus = isset($prakiraan["current_speed"])
                ? htmlspecialchars($prakiraan["current_speed"])
                : "N/A";
            $arah_arus = isset($prakiraan["current_to"])
                ? htmlspecialchars($prakiraan["current_to"])
                : "N/A";

            echo "<li>";
            echo "<strong>Jam:</strong> " . $waktu_lokal . " | ";
            echo "<strong>Cuaca:</strong> " . $cuaca . " | ";
            echo "<strong>Suhu:</strong> " . $suhu . "°C | ";
            echo "<strong>Kelembapan:</strong> " . $kelembapan . "% | ";
            echo "<strong>Kec. / Hembusan Angin:</strong> " .
                $kec_angin .
                " / " .
                $hembusan_angin .
                " knot | ";
            echo "<strong>Arah Angin:</strong> dari " . $arah_angin . " | ";
            echo "<strong>Gelombang:</strong> " .
                $tinggi_gelombang .
                " m (" .
                $kategori_gelombang .
                ") | ";
            echo "<strong>Kec. Arus:</strong> " . $kec_arus . " knot | ";
            echo "<strong>Arah Arus:</strong> ke " . $arah_arus;
            echo "</li>";
        }
        echo "</ul>";
    }
} else {
    echo "<p>Struktur data prakiraan cuaca maritim tidak ditemukan.</p>";
}

// Debugging $data
/*
echo "<pre>";
print_r($data);
echo "</pre>";
*/
?>
</body>
</html>
```

## Attribution / Sumber Data

**Perhatian!** Wajib untuk mencantumkan BMKG (Badan Meteorologi, Klimatologi, dan Geofisika) sebagai sumber data dan menampilkannya pada aplikasi atau sistem Anda.
