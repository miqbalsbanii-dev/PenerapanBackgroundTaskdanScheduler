# Praktikum 13 - Penerapan Background Task dan Scheduler

Repository ini berisi implementasi lengkap **Praktikum 13: Penerapan Background Task dan Scheduler** menggunakan Android Kotlin (ViewBinding & Kotlin DSL).

## Daftar Project

1. **`MyBroadcastReceiver`** (`id.ac.polbeng.depandienda.mybroadcastreceiver`)
   - **Static BroadcastReceiver (`SmsReceiver`)**: Menangkap event SMS masuk (`android.provider.Telephony.SMS_RECEIVED`), meminta runtime permission `RECEIVE_SMS`, dan menampilkan isi pesan pada `SmsReceiverActivity` bertema Dialog (`Theme.SmsReceiver.Dialog`).
   - **Dynamic BroadcastReceiver (`ACTION_DOWNLOAD_STATUS`)**: Simulasi unduhan 3 detik menggunakan `Handler(Looper.getMainLooper()).postDelayed` yang mengirimkan custom broadcast dan ditangkap receiver lokal menggunakan `ContextCompat.registerReceiver(..., RECEIVER_NOT_EXPORTED)`.

2. **`SimpleNotif`** (`id.ac.polbeng.depandienda.simplenotif`)
   - **Notification & NotificationChannel**: Menampilkan notifikasi menggunakan `NotificationCompat.Builder`, `NotificationManager`, dan runtime permission `POST_NOTIFICATIONS` (Android 13+).
   - **Task & Back Stack (`TaskStackBuilder`)**: Membuka `DetailActivity` dari tombol langsung maupun notifikasi dengan back stack menuju `MainActivity` (`launchMode="singleTop"` & `parentActivityName=".MainActivity"`).

3. **`MyAlarmManager`** (`id.ac.polbeng.depandienda.myalarmmanager`)
   - **One Time Alarm**: Memilih tanggal & waktu melalui `DatePickerFragment` dan `TimePickerFragment`, lalu menjadwalkan alarm sekali jalan (`AlarmManager.RTC_WAKEUP`).
   - **Repeating Alarm & Cancel Alarm**: Menjadwalkan alarm harian berulang dengan `setInexactRepeating(..., AlarmManager.INTERVAL_DAY, ...)` serta membatalkan alarm melalui `AlarmReceiver.cancelAlarm()`.

4. **`MyWorkManager`** (`id.ac.polbeng.depandienda.myworkmanager`)
   - **One-Time & Periodic WorkRequest**: Mengambil data cuaca dari OpenWeatherMap API di background menggunakan `MyWorker` (LoopJ `SyncHttpClient`) dengan constraint jaringan `NetworkType.CONNECTED`, menampilkan hasil via notifikasi, dan memantau status melalui `LiveData<WorkInfo>`.
   - **Cancel Periodic Task**: Membatalkan periodic task (interval 15 menit) menggunakan `workManager.cancelWorkById(...)`.
   - **Konfigurasi API Key**: Tambahkan `APP_ID="YOUR_OPENWEATHERMAP_API_KEY"` pada file `MyWorkManager/local.properties` sebelum menjalankan aplikasi.
