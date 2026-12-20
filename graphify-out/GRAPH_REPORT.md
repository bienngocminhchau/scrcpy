# Graph Report - scrcpy  (2026-12-20)

## Corpus Check
- 212 files · ~118,936 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 27 file(s) not represented in the graph (top: (none) 7, .bat 3, .build 3)

## Summary
- 2430 nodes · 5004 edges · 180 communities (141 shown, 39 thin omitted)
- Extraction: 81% EXTRACTED · 19% INFERRED · 0% AMBIGUOUS · INFERRED: 939 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `bd403d8c`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- ControlMessage
- cli.c
- test_str.c
- adb.c
- Device
- net.c
- android_motionevent_axis
- scrcpy (v1.11)
- sc_mutex_lock
- sc_mutex_destroy
- screen.c
- stdbool
- sc_control_msg_serialize
- java.lang.reflect.Method
- Options
- input_manager.c
- aoa_hid.c
- usb.c
- Size
- scrcpy
- .scrcpy
- test_vector.c
- ServiceManager
- ContentProvider
- Device.java
- unix/process.c
- test_adb_parser.c
- demuxer.c
- Build scrcpy
- Config
- icon.c
- android_metastate
- screen_otg.c
- `adb` issues
- .e
- android.os.IBinder
- recorder.c
- .Device
- Level
- android_motionevent_action
- decoder.c
- sc_input_manager_process_mouse_button
- v4l2_sink.c
- Client
- android_input_source
- receiver.c
- CodecOption
- .writeTo
- input.h
- fps_counter.c
- .internalStreamScreen
- java.io.FileDescriptor
- scrcpy (v1.24)
- Settings
- android_keyevent_flags
- Domande Frequenti (FAQ)
- 常见问题
- scrcpy (v1.23)
- app_prebuilt_deps_common
- keyboard_inject.c
- KeyComposition
- scrcpy (v1.22)
- scrcpy (v1.16)
- scrcpy (v1.19)
- scrcpy (v1.19)
- scrcpy (v1.21)
- scrcpy (v1.18)
- scrcpy (v1.22)
- scrcpy (v1.15)
- android_motion_range
- clock.c
- Input control
- Eingabesteuerung
- Input di controlli
- 機能
- Özellikler
- 输入控制
- strdup
- mouse_inject.c
- Features
- Connection
- Funktionalitäten
- Verbindung
- Other mirroring options
- Connessione
- Funzionalità
- Funcionalidades
- Características
- Conexión
- 连接
- 功能介绍
- android_input_source_class
- android_motionevent_buttons
- sc_screen_otg_process_key
- video_buffer.c
- Andere Spiegel-Optionen
- Opsi pencerminan lainnya
- Altre opzioni di trasmissione
- Otras opciones
- Control
- 其他镜像设置
- Problemi di `adb`
- 자주하는 질문 (FAQ)
- `adb` 相关问题
- Window configuration
- Capture configuration
- Aufnahmekonfiguration
- Fensterkonfiguration
- Konfigurasi Jendela
- Configurazione di acquisizione
- Configurazione della finestra
- 他のミラーリングオプション
- ウィンドウ構成
- キャプチャ構成
- 入力制御
- Outras opções de espelhamento
- Controle de entrada
- Configuração de captura
- Configuração de janela
- Configuración de captura
- Configuración de la ventana
- Ekran yakalama ayarları
- Girdi kontrolü
- Diğer ekran yakalama seçenekleri
- Pencere ayarları
- 窗口设置
- 采集设置
- 視窗調整
- 其他鏡像選項
- android.media.MediaCodecInfo
- android_motionevent_edge_touch_flags
- android_motionevent_tool_type
- Menangkap konfigurasi
- Kontrol masukan
- Fitur
- 功能
- 畫面擷取
- test_cbuf.c
- Ponytail, lazy senior dev mode
- Installation der App
- Get the app
- Koneksi
- Ottieni l'app
- Conexão
- Obter o app
- Consigue la app
- Uygulamayı indirin
- 获取本程序
- 連線
- 輸入控制
- .getUtf8TruncationIndex
- .streamScreen
- Dapatkan aplikasinya
- キャプチャ
- アプリの取得
- 下載/獲取軟體
- windows_ctrl_handler
- test_queue.c
- Yakalama
- .claude/CLAUDE.md
- install_release.sh
- release.sh
- run-scrcpy.sh
- build_without_gradle.sh
- build-wrapper.sh

## God Nodes (most connected - your core abstractions)
1. `scrcpy()` - 56 edges
2. `Options` - 51 edges
3. `android_motionevent_axis` - 46 edges
4. `sc_mutex_lock()` - 40 edges
5. `sc_mutex_unlock()` - 39 edges
6. `Device` - 38 edges
7. `ControlMessage` - 37 edges
8. `sc_input_manager_process_key()` - 29 edges
9. `ServiceManager` - 26 edges
10. `sc_mutex_destroy()` - 25 edges

## Surprising Connections (you probably didn't know these)
- `sc_server_init()` --calls--> `sc_adb_tunnel_init()`  [INFERRED]
  app/src/server.c → app/src/adb/adb_tunnel.c
- `scrcpy()` --calls--> `sc_decoder_init()`  [INFERRED]
  app/src/scrcpy.c → app/src/decoder.c
- `scrcpy()` --calls--> `sc_decoder_add_sink()`  [INFERRED]
  app/src/scrcpy.c → app/src/decoder.c
- `sc_input_manager_process_key()` --calls--> `sc_screen_resize_to_pixel_perfect()`  [INFERRED]
  app/src/input_manager.c → app/src/screen.c
- `scrcpy()` --calls--> `sc_keyboard_inject_init()`  [INFERRED]
  app/src/scrcpy.c → app/src/keyboard_inject.c

## Import Cycles
- None detected.

## Communities (180 total, 39 thin omitted)

### Community 0 - "ControlMessage"
Cohesion: 0.06
Nodes (8): ControlMessage, ControlMessageReader, Point, Pointer, PointersState, Position, ControlMessageReaderTest, StringUtilsTest

### Community 1 - "cli.c"
Cohesion: 0.06
Nodes (59): guess_record_format(), parse_args_with_getopt(), parse_bit_rate(), parse_buffering_time(), parse_display_id(), parse_integer_arg(), parse_integers_arg(), parse_ip() (+51 more)

### Community 2 - "test_str.c"
Cohesion: 0.07
Nodes (43): sc_adb_parse_device_ip_from_line(), get_icon_path(), find_muxer(), get_server_path(), push_server(), sc_file_get_executable_path(), sc_file_is_regular(), build_cmd() (+35 more)

### Community 3 - "adb.c"
Cohesion: 0.08
Nodes (42): argv_to_string(), sc_adb_device_get_type(), sc_adb_device_move(), process_check_success_internal(), process_check_success_intr(), sc_adb_accept_device(), sc_adb_connect(), sc_adb_device_check_state() (+34 more)

### Community 4 - "Device"
Cohesion: 0.07
Nodes (7): Controller, Runnable, DesktopConnection, Device, ClipboardListener, RotationListener, DeviceMessageSender

### Community 5 - "net.c"
Cohesion: 0.10
Nodes (34): enable_tunnel_forward_any_port(), enable_tunnel_reverse_any_port(), listen_on_port(), sc_adb_tunnel_close(), sc_adb_tunnel_init(), sc_adb_tunnel_open(), connect_and_read_byte(), connect_to_server() (+26 more)

### Community 6 - "android_motionevent_axis"
Cohesion: 0.04
Nodes (46): android_motionevent_axis, AMOTION_EVENT_AXIS_BRAKE, AMOTION_EVENT_AXIS_DISTANCE, AMOTION_EVENT_AXIS_GAS, AMOTION_EVENT_AXIS_GENERIC_1, AMOTION_EVENT_AXIS_GENERIC_10, AMOTION_EVENT_AXIS_GENERIC_11, AMOTION_EVENT_AXIS_GENERIC_12 (+38 more)

### Community 7 - "scrcpy (v1.11)"
Cohesion: 0.05
Nodes (44): APK 실행하기, bit-rate 변경, Crop (잘라내기), Linux (리눅스), macOS (맥 OS), scrcpy (v1.11), _scrcpy_ 인 이유?, SSH tunnel (+36 more)

### Community 8 - "sc_mutex_lock"
Cohesion: 0.11
Nodes (32): sc_controller_stop(), run_file_pusher(), sc_file_pusher_request(), sc_file_pusher_stop(), sc_fps_counter_interrupt(), sc_fps_counter_start(), sc_frame_buffer_consume(), sc_frame_buffer_push() (+24 more)

### Community 9 - "sc_mutex_destroy"
Cohesion: 0.11
Nodes (35): sc_file_pusher_destroy(), sc_file_pusher_init(), sc_file_pusher_request_destroy(), sc_fps_counter_destroy(), sc_fps_counter_init(), sc_frame_buffer_destroy(), sc_frame_buffer_init(), sc_opengl_init() (+27 more)

### Community 10 - "screen.c"
Cohesion: 0.11
Nodes (32): event_loop(), apply_pending_resize(), create_texture(), event_watcher(), get_initial_optimal_size(), get_optimal_size(), get_preferred_display_bounds(), get_rotated_size() (+24 more)

### Community 14 - "sc_control_msg_serialize"
Cohesion: 0.13
Nodes (31): sc_control_msg_serialize(), to_fixed_point_16(), write_position(), write_string(), sc_read16be(), sc_write16be(), sc_write32be(), sc_write64be() (+23 more)

### Community 17 - "input_manager.c"
Cohesion: 0.15
Nodes (27): sc_control_msg_log(), sc_controller_push_msg(), action_app_switch(), action_back(), action_home(), action_menu(), action_power(), action_volume_down() (+19 more)

### Community 18 - "aoa_hid.c"
Cohesion: 0.15
Nodes (26): run_aoa_thread(), sc_aoa_push_hid_event(), sc_aoa_register_hid(), sc_aoa_send_hid_event(), sc_aoa_set_hid_report_desc(), sc_aoa_setup_hid(), sc_aoa_unregister_hid(), sc_hid_event_destroy() (+18 more)

### Community 19 - "usb.c"
Cohesion: 0.13
Nodes (20): event_loop(), scrcpy_otg(), read_string(), sc_usb_accept_device(), sc_usb_connect(), sc_usb_destroy(), sc_usb_device_destroy(), sc_usb_device_move() (+12 more)

### Community 21 - "scrcpy"
Cohesion: 0.12
Nodes (23): sc_controller_join(), sc_controller_start(), sc_demuxer_add_sink(), sc_demuxer_init(), sc_demuxer_join(), sc_demuxer_start(), sc_file_pusher_join(), sc_file_pusher_start() (+15 more)

### Community 22 - ".scrcpy"
Cohesion: 0.09
Nodes (5): Server, Device.ClipboardListener, Runnable, Runnable, Runnable

### Community 23 - "test_vector.c"
Cohesion: 0.15
Nodes (22): sc_char_array_move(), sc_char_array_reverse(), sc_char_array_rotate_left(), sc_char_array_rotate_right(), sc_vector_clamp_(), sc_vector_max_(), sc_vector_min_(), sc_vector_reallocdata_() (+14 more)

### Community 24 - "ServiceManager"
Cohesion: 0.13
Nodes (3): IOnPrimaryClipChangedListener.Stub, ServiceManager, StatusBarManager

### Community 25 - "ContentProvider"
Cohesion: 0.16
Nodes (3): SettingsException, ActivityManager, ContentProvider

### Community 27 - "unix/process.c"
Cohesion: 0.11
Nodes (4): sc_process_close(), sc_process_execute_p(), sc_process_terminate(), sc_process_wait()

### Community 28 - "test_adb_parser.c"
Cohesion: 0.25
Nodes (21): sc_adb_device_destroy(), sc_adb_devices_destroy(), sc_adb_parse_device_ip_from_output(), sc_adb_parse_devices(), main(), test_adb_devices(), test_adb_devices_corrupted(), test_adb_devices_cr() (+13 more)

### Community 29 - "demuxer.c"
Cohesion: 0.19
Nodes (15): push_packet_to_sinks(), run_demuxer(), sc_demuxer_close_first_sinks(), sc_demuxer_close_sinks(), sc_demuxer_open_sinks(), sc_demuxer_push_packet(), sc_demuxer_recv_packet(), device_msg_deserialize() (+7 more)

### Community 30 - "Build scrcpy"
Cohesion: 0.09
Nodes (22): Branches, Build, Build scrcpy, Common steps, Cross-compile from Linux, Debian/Ubuntu, `dev`, Docker (+14 more)

### Community 32 - "icon.c"
Cohesion: 0.14
Nodes (8): asprintf(), vasprintf(), decode_image(), load_from_path(), scrcpy_icon_destroy(), scrcpy_icon_load(), to_sdl_pixel_format(), sc_screen_otg_init()

### Community 34 - "android_metastate"
Cohesion: 0.11
Nodes (19): android_metastate, AMETA_ALT_LEFT_ON, AMETA_ALT_ON, AMETA_ALT_RIGHT_ON, AMETA_CAPS_LOCK_ON, AMETA_CTRL_LEFT_ON, AMETA_CTRL_ON, AMETA_CTRL_RIGHT_ON (+11 more)

### Community 35 - "screen_otg.c"
Cohesion: 0.18
Nodes (12): sc_action_from_sdl_mousebutton_type(), sc_mouse_button_from_sdl(), sc_mouse_buttons_state_from_sdl(), sc_screen_otg_get_mouse_capture(), sc_screen_otg_handle_event(), sc_screen_otg_is_mouse_capture_key(), sc_screen_otg_process_mouse_button(), sc_screen_otg_process_mouse_motion() (+4 more)

### Community 36 - "`adb` issues"
Cohesion: 0.11
Nodes (19): `adb` issues, `adb` not found, Client issues, Command line on Windows, Conflicts between adb versions, Control issues, Crashes, Device disconnected (+11 more)

### Community 39 - "recorder.c"
Cohesion: 0.24
Nodes (15): run_recorder(), sc_record_packet_delete(), sc_record_packet_new(), sc_recorder_close(), sc_recorder_destroy(), sc_recorder_get_format_name(), sc_recorder_open(), sc_recorder_packet_sink_close() (+7 more)

### Community 40 - ".Device"
Cohesion: 0.15
Nodes (3): IRotationWatcher.Stub, DisplayInfo, DisplayManager

### Community 41 - "Level"
Cohesion: 0.12
Nodes (8): InvalidDisplayIdException, Level, DEBUG, ERROR, INFO, VERBOSE, WARN, Thread.UncaughtExceptionHandler

### Community 42 - "android_motionevent_action"
Cohesion: 0.12
Nodes (16): android_motionevent_action, AMOTION_EVENT_ACTION_BUTTON_PRESS, AMOTION_EVENT_ACTION_BUTTON_RELEASE, AMOTION_EVENT_ACTION_CANCEL, AMOTION_EVENT_ACTION_DOWN, AMOTION_EVENT_ACTION_HOVER_ENTER, AMOTION_EVENT_ACTION_HOVER_EXIT, AMOTION_EVENT_ACTION_HOVER_MOVE (+8 more)

### Community 43 - "decoder.c"
Cohesion: 0.22
Nodes (12): push_frame_to_sinks(), sc_decoder_add_sink(), sc_decoder_close(), sc_decoder_close_first_sinks(), sc_decoder_close_sinks(), sc_decoder_init(), sc_decoder_open(), sc_decoder_open_sinks() (+4 more)

### Community 44 - "sc_input_manager_process_mouse_button"
Cohesion: 0.17
Nodes (11): sc_touch_action_from_sdl(), inverse_point(), sc_input_manager_handle_event(), sc_input_manager_process_mouse_button(), sc_input_manager_process_mouse_motion(), sc_input_manager_process_mouse_wheel(), sc_input_manager_process_touch(), simulate_virtual_finger() (+3 more)

### Community 45 - "v4l2_sink.c"
Cohesion: 0.20
Nodes (11): encode_and_write_frame(), find_muxer(), rescale_packet(), run_v4l2_sink(), sc_v4l2_frame_sink_close(), sc_v4l2_frame_sink_push(), sc_v4l2_sink_destroy(), sc_v4l2_sink_init() (+3 more)

### Community 46 - "Client"
Cohesion: 0.12
Nodes (16): Client, Controller, Debug the server, Hack, Hidden methods, Initialization, Input events injection, Overview (+8 more)

### Community 47 - "android_input_source"
Cohesion: 0.13
Nodes (15): android_input_source, AINPUT_SOURCE_BLUETOOTH_STYLUS, AINPUT_SOURCE_DPAD, AINPUT_SOURCE_GAMEPAD, AINPUT_SOURCE_JOYSTICK, AINPUT_SOURCE_KEYBOARD, AINPUT_SOURCE_MOUSE, AINPUT_SOURCE_MOUSE_RELATIVE (+7 more)

### Community 48 - "receiver.c"
Cohesion: 0.19
Nodes (10): sc_control_msg_destroy(), process_msg(), run_controller(), sc_controller_destroy(), sc_controller_init(), process_msg(), process_msgs(), receiver_destroy() (+2 more)

### Community 50 - ".writeTo"
Cohesion: 0.26
Nodes (3): DeviceMessage, DeviceMessageWriter, DeviceMessageWriterTest

### Community 51 - "input.h"
Cohesion: 0.14
Nodes (13): android_input_event_type, AINPUT_EVENT_TYPE_KEY, AINPUT_EVENT_TYPE_MOTION, android_keyboard_type, AINPUT_KEYBOARD_TYPE_ALPHABETIC, AINPUT_KEYBOARD_TYPE_NON_ALPHABETIC, AINPUT_KEYBOARD_TYPE_NONE, android_keyevent_action (+5 more)

### Community 52 - "fps_counter.c"
Cohesion: 0.26
Nodes (11): check_interval_expired(), display_fps(), is_started(), run_fps_counter(), sc_fps_counter_add_rendered_frame(), sc_fps_counter_add_skipped_frame(), sc_fps_counter_is_started(), sc_fps_counter_stop() (+3 more)

### Community 57 - "scrcpy (v1.24)"
Cohesion: 0.15
Nodes (13): Articles, Common issues, Contact, Custom paths, Developers, How to build?, Licence, Requirements (+5 more)

### Community 59 - "android_keyevent_flags"
Cohesion: 0.17
Nodes (12): android_keyevent_flags, AKEY_EVENT_FLAG_CANCELED, AKEY_EVENT_FLAG_CANCELED_LONG_PRESS, AKEY_EVENT_FLAG_EDITOR_ACTION, AKEY_EVENT_FLAG_FALLBACK, AKEY_EVENT_FLAG_FROM_SYSTEM, AKEY_EVENT_FLAG_KEEP_TOUCH_MODE, AKEY_EVENT_FLAG_LONG_PRESS (+4 more)

### Community 60 - "Domande Frequenti (FAQ)"
Cohesion: 0.17
Nodes (11): Crash, Crash del compositore KWin, Domande Frequenti (FAQ), Eccezione, I caratteri speciali non funzionano, La qualità è bassa, Linea di comando in Windows, Mouse e tastiera non funzionano (+3 more)

### Community 61 - "常见问题"
Cohesion: 0.17
Nodes (11): KWin compositor 崩溃, Wayland相关的问题, Windows命令行, 客户端相关问题, 崩溃, 常见问题, 异常, 控制相关问题 (+3 more)

### Community 62 - "scrcpy (v1.23)"
Cohesion: 0.17
Nodes (12): Articoli (in inglese), Come compilare?, Contatti, Esecuzione, Licenza (in inglese), Path personalizzati, Perchè _scrcpy_?, Problemi comuni (+4 more)

### Community 63 - "app_prebuilt_deps_common"
Cohesion: 0.18
Nodes (5): prepare-adb.sh script, prepare-ffmpeg-win32.sh script, prepare-ffmpeg-win64.sh script, prepare-libusb.sh script, prepare-sdl.sh script

### Community 64 - "keyboard_inject.c"
Cohesion: 0.27
Nodes (7): autocomplete_metastate(), convert_input_key(), convert_keycode(), convert_keycode_action(), convert_meta_state(), sc_key_processor_process_key(), sc_keyboard_inject_init()

### Community 66 - "scrcpy (v1.22)"
Cohesion: 0.18
Nodes (11): Artikel (auf Englisch), Ausführen, Entwickler, Licence, Personalisierte Pfade, scrcpy (v1.22), Selbst bauen?, Tastenkürzel (+3 more)

### Community 67 - "scrcpy (v1.16)"
Cohesion: 0.18
Nodes (11): Artikel, Bagaimana Cara membangun?, Jalur kustom, Lisensi, Masalah umum, Mengapa _scrcpy_?, Menjalankan, Pengembang (+3 more)

### Community 68 - "scrcpy (v1.19)"
Cohesion: 0.18
Nodes (11): scrcpy (v1.19), なぜ _scrcpy_?, よくある質問, カスタムパス, ショートカット, ビルド方法は?, ライセンス, 実行 (+3 more)

### Community 69 - "scrcpy (v1.19)"
Cohesion: 0.18
Nodes (11): Artigos, Atalhos, Caminhos personalizados, Como compilar?, Desenvolvedores, Executar, Licença, Por quê _scrcpy_? (+3 more)

### Community 70 - "scrcpy (v1.21)"
Cohesion: 0.18
Nodes (11): Artículos, Atajos, ¿Cómo construir (BUILD)?, Desarrolladores, Ejecutar, Licencia, Path personalizado, ¿Por qué _scrcpy_? (+3 more)

### Community 71 - "scrcpy (v1.18)"
Cohesion: 0.18
Nodes (11): Geliştiriciler, Gereksinimler, Kısayollar, Lisans, Makaleler, Nasıl derlenir?, Neden _scrcpy_?, scrcpy (v1.18) (+3 more)

### Community 72 - "scrcpy (v1.22)"
Cohesion: 0.18
Nodes (11): scrcpy (v1.22), 为什么叫 _scrcpy_ ？, 如何构建？, 常见问题, 开发者, 快捷键, 相关文章, 系统要求 (+3 more)

### Community 73 - "scrcpy (v1.15)"
Cohesion: 0.18
Nodes (11): Licence, scrcpy (v1.15), 執行, 如何編譯？, 常見問題, 快捷鍵, 為何叫 _scrcpy_ ？, 相關文章 (+3 more)

### Community 74 - "android_motion_range"
Cohesion: 0.20
Nodes (10): android_motion_range, AINPUT_MOTION_RANGE_ORIENTATION, AINPUT_MOTION_RANGE_PRESSURE, AINPUT_MOTION_RANGE_SIZE, AINPUT_MOTION_RANGE_TOOL_MAJOR, AINPUT_MOTION_RANGE_TOOL_MINOR, AINPUT_MOTION_RANGE_TOUCH_MAJOR, AINPUT_MOTION_RANGE_TOUCH_MINOR (+2 more)

### Community 75 - "clock.c"
Cohesion: 0.38
Nodes (7): sc_clock_estimate(), sc_clock_init(), sc_clock_to_system_time(), sc_clock_update(), main(), test_large_rolling_sum(), test_small_rolling_sum()

### Community 76 - "Input control"
Cohesion: 0.20
Nodes (10): Copy-paste, Input control, Key repeat, OTG, Physical keyboard simulation (HID), Physical mouse simulation (HID), Pinch-to-zoom, Right-click and middle-click (+2 more)

### Community 77 - "Eingabesteuerung"
Cohesion: 0.20
Nodes (10): Copy-paste, Eingabesteuerung, Geräte-Bildschirm drehen, OTG, Rechtsklick und Mittelklick, Simulation einer physischen Maus mit HID, Simulation einer physischen Tastatur mit HID, Textinjektions-Vorliebe (+2 more)

### Community 78 - "Input di controlli"
Cohesion: 0.20
Nodes (10): Click destro e click centrale, Copia-incolla, Input di controlli, OTG, Pizzica per zoomare (pinch-to-zoom), Preferenze di invio del testo, Ripetizione di tasti, Rotazione dello schermo del dispostivo (+2 more)

### Community 79 - "機能"
Cohesion: 0.20
Nodes (10): APKのインストール, SSHトンネル, デバイスにファイルを送る, デバイス接続での自動起動, ファイルのドロップ, マルチデバイス, ワイヤレス, 接続 (+2 more)

### Community 80 - "Özellikler"
Cohesion: 0.20
Nodes (10): APK kurulumu, Bağlantı, Birden fazla cihaz, Cihaz bağlantısı ile otomatik başlatma, Dosya bırakma, Dosyayı cihaza gönderme, Kablosuz, Ses iletimi (+2 more)

### Community 81 - "输入控制"
Cohesion: 0.20
Nodes (10): OTG, 双指缩放, 右键和中键, 复制粘贴, 按键重复, 文本注入偏好, 旋转设备屏幕, 物理键盘模拟 (HID) (+2 more)

### Community 82 - "strdup"
Cohesion: 0.22
Nodes (8): sc_adb_parse_device(), strdup(), is_apk(), sc_input_manager_process_file(), sc_key_processor_process_text(), sc_recorder_init(), sc_file_executable_exists(), sc_file_get_executable_path()

### Community 83 - "mouse_inject.c"
Cohesion: 0.36
Nodes (8): convert_mouse_action(), convert_mouse_buttons(), convert_touch_action(), sc_mouse_inject_init(), sc_mouse_processor_process_mouse_click(), sc_mouse_processor_process_mouse_motion(), sc_mouse_processor_process_mouse_scroll(), sc_mouse_processor_process_touch()

### Community 85 - "Features"
Cohesion: 0.22
Nodes (9): Audio forwarding, Buffering, Capture, Features, File drop, Install APK, Push file to device, Recording (+1 more)

### Community 86 - "Connection"
Cohesion: 0.22
Nodes (9): Automatic, Autostart on device connection, Connection, Manual, Multi-devices, Remote ADB server, SSH tunnel, TCP/IP (wireless) (+1 more)

### Community 87 - "Funktionalitäten"
Cohesion: 0.22
Nodes (9): APK installieren, Audioweitergabe, Aufnahme, Aufnehmen von Videos, Buffering, Datei auf Gerät schieben, Dateien ablegen, Funktionalitäten (+1 more)

### Community 88 - "Verbindung"
Cohesion: 0.22
Nodes (9): Automatisch, Autostart beim Verbinden eines Gerätes, Manuell, Mehrere Geräte, Remote ADB Server, SSH Tunnel, TCP/IP Kabellos, Tunnel (+1 more)

### Community 89 - "Other mirroring options"
Cohesion: 0.22
Nodes (9): Disable screensaver, Display, Other mirroring options, Power off on close, Power on on start, Read-only, Show touches, Stay awake (+1 more)

### Community 90 - "Connessione"
Cohesion: 0.22
Nodes (9): Automatico, Avvio automativo alla connessione del dispositivo, Connessione, Manuale, Multi dispositivo, Server ADB remoto, SSH tunnel, TCP/IP (wireless) (+1 more)

### Community 91 - "Funzionalità"
Cohesion: 0.22
Nodes (9): Buffering, Cattura, Funzionalità, Inoltro dell'audio, Installare APK, Registrazione, Rilascio di file, Trasferimento di file verso il dispositivo (+1 more)

### Community 92 - "Funcionalidades"
Cohesion: 0.22
Nodes (9): Buffering, Captura, Encaminhamento de áudio, Enviar arquivo para dispositivo, Funcionalidades, Gravando, Instalar APK, Soltar arquivo (+1 more)

### Community 93 - "Características"
Cohesion: 0.22
Nodes (9): Arrastrar y soltar archivos, Buffering, Capturas y grabaciones, Características, Enviar archivos al dispositivo, Envío de Audio, Grabación, Instalar APKs (+1 more)

### Community 94 - "Conexión"
Cohesion: 0.22
Nodes (9): Automático, Conexión, Iniciar automáticamente al detectar dispositivo, Manual, Múltiples dispositivos, Servidor ADB remoto, TCP/IP (Inalámbrica), Túnel SSH (+1 more)

### Community 95 - "连接"
Cohesion: 0.22
Nodes (9): SSH 隧道, TCP/IP （无线）, 在设备连接时自动启动, 多设备, 手动配置, 自动配置, 远程ADB服务器, 连接 (+1 more)

### Community 96 - "功能介绍"
Cohesion: 0.22
Nodes (9): v4l2loopback, 功能介绍, 安装APK, 将文件推送至设备, 屏幕录制, 文件拖放, 缓冲, 采集 (+1 more)

### Community 97 - "android_input_source_class"
Cohesion: 0.25
Nodes (8): android_input_source_class, AINPUT_SOURCE_CLASS_BUTTON, AINPUT_SOURCE_CLASS_JOYSTICK, AINPUT_SOURCE_CLASS_MASK, AINPUT_SOURCE_CLASS_NAVIGATION, AINPUT_SOURCE_CLASS_NONE, AINPUT_SOURCE_CLASS_POINTER, AINPUT_SOURCE_CLASS_POSITION

### Community 98 - "android_motionevent_buttons"
Cohesion: 0.25
Nodes (8): android_motionevent_buttons, AMOTION_EVENT_BUTTON_BACK, AMOTION_EVENT_BUTTON_FORWARD, AMOTION_EVENT_BUTTON_PRIMARY, AMOTION_EVENT_BUTTON_SECONDARY, AMOTION_EVENT_BUTTON_STYLUS_PRIMARY, AMOTION_EVENT_BUTTON_STYLUS_SECONDARY, AMOTION_EVENT_BUTTON_TERTIARY

### Community 99 - "sc_screen_otg_process_key"
Cohesion: 0.25
Nodes (5): sc_action_from_sdl_keyboard_type(), sc_keycode_from_sdl(), sc_mods_state_from_sdl(), sc_scancode_from_sdl(), sc_screen_otg_process_key()

### Community 100 - "video_buffer.c"
Cohesion: 0.50
Nodes (6): run_buffering(), sc_video_buffer_consume(), sc_video_buffer_frame_delete(), sc_video_buffer_frame_new(), sc_video_buffer_offer(), sc_video_buffer_push()

### Community 101 - "Andere Spiegel-Optionen"
Cohesion: 0.25
Nodes (8): Andere Spiegel-Optionen, Anzeige, Anzeigen von Berührungen, Ausschalten beim Schließen, Bildschirm ausschalten, Bildschirmschoner deaktivieren, Lesezugriff, Wach bleiben

### Community 102 - "Opsi pencerminan lainnya"
Cohesion: 0.25
Nodes (8): Hanya-baca, Layar, Matikan layar, Nonaktifkan screensaver, Opsi pencerminan lainnya, Render frame kedaluwarsa, Tetap terjaga, Tunjukkan sentuhan

### Community 103 - "Altre opzioni di trasmissione"
Cohesion: 0.25
Nodes (8): Altre opzioni di trasmissione, Disabilitare il salvaschermo, Mantenere sbloccato, Mostrare i tocchi, Schermo, "Sola lettura", Spegnere lo schermo, Spegnimento alla chiusura

### Community 104 - "Otras opciones"
Cohesion: 0.25
Nodes (8): Apagar al cerrar la aplicación, Apagar la pantalla, Desactivar protector de pantalla, Mostrar clicks, Otras opciones, Pantalla, Permanecer activo, Solo lectura ("Read-only")

### Community 105 - "Control"
Cohesion: 0.25
Nodes (8): Botón derecho y botón del medio, Control, Copiar y pegar, Emular teclado físico (HID), Pellizcar para zoom, Preferencias de inyección de texto, Repetir tecla, Rotar pantalla del dispositivo

### Community 106 - "其他镜像设置"
Cohesion: 0.25
Nodes (8): 保持常亮, 关闭屏保, 关闭设备屏幕, 其他镜像设置, 只读, 显示屏, 显示触摸, 退出时息屏

### Community 107 - "Problemi di `adb`"
Cohesion: 0.29
Nodes (7): `adb` not found (`adb` non trovato), Conflitti tra versioni di adb, Device disconnected (Dispositivo disconnesso), Device not detected (Dispositivo non rilevato), Device unauthorized (Dispositivo non autorizzato), Più dispositivi connessi, Problemi di `adb`

### Community 108 - "자주하는 질문 (FAQ)"
Cohesion: 0.29
Nodes (6): HiDPI display의 화질이 낮습니다., KWin compositor가 실행되지 않습니다, Windows 운영체제에서, 디바이스가 발견되지 않습니다., 내 디바이스의 미러링만 가능하고, 디바이스와 상호작용을 할 수 없습니다., 마우스 클릭이 다른 곳에 적용됩니다., 자주하는 질문 (FAQ)

### Community 109 - "`adb` 相关问题"
Cohesion: 0.29
Nodes (7): `adb` 相关问题, adb版本之间冲突, 已连接多个设备, 找不到`adb`, 未检测到设备, 设备断开连接, 设备未授权

### Community 110 - "Window configuration"
Cohesion: 0.29
Nodes (7): Always on top, Borderless, Fullscreen, Position and size, Rotation, Title, Window configuration

### Community 111 - "Capture configuration"
Cohesion: 0.29
Nodes (7): Capture configuration, Change bit-rate, Crop, Encoder, Limit frame rate, Lock video orientation, Reduce size

### Community 112 - "Aufnahmekonfiguration"
Cohesion: 0.29
Nodes (7): Aufnahmekonfiguration, Encoder, Feststellen der Videoorientierung, Größe reduzieren, Limitieren der Bildwiederholrate, Zuschneiden, Ändern der Bit-Rate

### Community 113 - "Fensterkonfiguration"
Cohesion: 0.29
Nodes (7): Fensterkonfiguration, Immer im Vordergrund, Position und Größe, Rahmenlos, Rotation, Titel, Vollbild

### Community 114 - "Konfigurasi Jendela"
Cohesion: 0.29
Nodes (7): Jendela tanpa batas, Judul, Konfigurasi Jendela, Layar penuh, Posisi dan ukuran, Rotasi, Selalu di atas

### Community 115 - "Configurazione di acquisizione"
Cohesion: 0.29
Nodes (7): Blocca orientamento del video, Cambia bit-rate (velocità di trasmissione), Codificatore, Configurazione di acquisizione, Limitare il frame rate (frequenza di fotogrammi), Riduci dimensione, Ritaglio

### Community 116 - "Configurazione della finestra"
Cohesion: 0.29
Nodes (7): Configurazione della finestra, Posizione e dimensione, Rotazione, Schermo intero, Sempre in primo piano, Senza bordi, Titolo

### Community 117 - "他のミラーリングオプション"
Cohesion: 0.29
Nodes (7): Read-only　リードオンリー, スクリーンセーバー無効, タッチを表示, ディスプレイ, 他のミラーリングオプション, 画面OFF, 起動状態にする

### Community 118 - "ウィンドウ構成"
Cohesion: 0.29
Nodes (7): ウィンドウ構成, タイトル, フルスクリーン, ボーダーレス, 位置とサイズ, 回転, 常に画面のトップ

### Community 119 - "キャプチャ構成"
Cohesion: 0.29
Nodes (7): エンコーダ, キャプチャ構成, サイズ削減, トリミング, ビットレート変更, ビデオの向きをロックする, フレームレート制限

### Community 120 - "入力制御"
Cohesion: 0.29
Nodes (7): キーの繰り返し, コピー-ペースト, テキストインジェクション環境設定, デバイス画面の回転, ピンチしてズームする, 入力制御, 右クリックと真ん中クリック

### Community 121 - "Outras opções de espelhamento"
Cohesion: 0.29
Nodes (7): Apenas leitura, Desativar descanso de tela, Desligar tela, Display, Mostrar toques, Outras opções de espelhamento, Permanecer ativo

### Community 122 - "Controle de entrada"
Cohesion: 0.29
Nodes (7): Clique-direito e clique-do-meio, Controle de entrada, Copiar-colar, Pinçar para dar zoom, Preferência de injeção de texto, Repetir tecla, Rotacionar a tela do dispositivo

### Community 123 - "Configuração de captura"
Cohesion: 0.29
Nodes (7): Configuração de captura, Cortar, Encoder, Limitar frame rate, Mudar bit-rate, Reduzir tamanho, Travar orientação do vídeo

### Community 124 - "Configuração de janela"
Cohesion: 0.29
Nodes (7): Configuração de janela, Posição e tamanho, Rotação, Sem bordas, Sempre no topo, Tela cheia, Título

### Community 125 - "Configuración de captura"
Cohesion: 0.29
Nodes (7): Cambiar el bit-rate, Codificador, Configuración de captura, Fijar la rotación del video, Limitar los fps, Recortar, Reducir la definición

### Community 126 - "Configuración de la ventana"
Cohesion: 0.29
Nodes (7): Configuración de la ventana, Pantalla completa, Posición y tamaño, Rotación, Siempre adelante, Sin bordes, Título

### Community 127 - "Ekran yakalama ayarları"
Cohesion: 0.29
Nodes (7): Bit-oranı değiştirme, Boyut azaltma, Ekran yakalama ayarları, Kesme, Kodlayıcı, Video yönünü kilitleme, Çerçeve oranı sınırlama

### Community 128 - "Girdi kontrolü"
Cohesion: 0.29
Nodes (7): Cihaz ekranını dönderme, Girdi kontrolü, İki parmak ile yakınlaştırma, Kopyala yapıştır, Metin gönderme tercihi, Sağ-tık ve Orta-tık, Tuş tekrarı

### Community 129 - "Diğer ekran yakalama seçenekleri"
Cohesion: 0.29
Nodes (7): Diğer ekran yakalama seçenekleri, Dokunuşları gösterme, Ekran, Ekran koruyucuyu devre dışı bırakma, Ekranı kapatma, Uyanık kalma, Yazma korumalı

### Community 130 - "Pencere ayarları"
Cohesion: 0.29
Nodes (7): Döndürme, Her zaman üstte, İsim, Kenarlıklar, Konum ve, Pencere ayarları, Tam ekran

### Community 131 - "窗口设置"
Cohesion: 0.29
Nodes (7): 位置和大小, 保持窗口在最前, 全屏, 旋转, 无边框, 标题, 窗口设置

### Community 132 - "采集设置"
Cohesion: 0.29
Nodes (7): 修改码率, 画面裁剪, 编码器, 采集设置, 锁定屏幕方向, 降低分辨率, 限制帧率

### Community 133 - "視窗調整"
Cohesion: 0.29
Nodes (7): 位置 & 大小, 保持最上層, 全螢幕, 旋轉, 標題, 無邊框, 視窗調整

### Community 134 - "其他鏡像選項"
Cohesion: 0.29
Nodes (7): 保持清醒, 其他鏡像選項, 唯讀, 關閉螢幕, 顯示螢幕, 顯示觸控點, 顯示過期的幀

### Community 136 - "android_motionevent_edge_touch_flags"
Cohesion: 0.33
Nodes (6): android_motionevent_edge_touch_flags, AMOTION_EVENT_EDGE_FLAG_BOTTOM, AMOTION_EVENT_EDGE_FLAG_LEFT, AMOTION_EVENT_EDGE_FLAG_NONE, AMOTION_EVENT_EDGE_FLAG_RIGHT, AMOTION_EVENT_EDGE_FLAG_TOP

### Community 137 - "android_motionevent_tool_type"
Cohesion: 0.33
Nodes (6): android_motionevent_tool_type, AMOTION_EVENT_TOOL_TYPE_ERASER, AMOTION_EVENT_TOOL_TYPE_FINGER, AMOTION_EVENT_TOOL_TYPE_MOUSE, AMOTION_EVENT_TOOL_TYPE_STYLUS, AMOTION_EVENT_TOOL_TYPE_UNKNOWN

### Community 138 - "Menangkap konfigurasi"
Cohesion: 0.33
Nodes (6): Batasi frekuensi gambar, Kunci orientasi video, Memotong, Menangkap konfigurasi, Mengurangi ukuran, Ubah kecepatan bit

### Community 139 - "Kontrol masukan"
Cohesion: 0.33
Nodes (6): Cubit untuk memperbesar/memperkecil, Kontrol masukan, Preferensi injeksi teks, Putar layar perangkat, Salin-tempel, Ulangi kunci

### Community 140 - "Fitur"
Cohesion: 0.33
Nodes (6): Dorong file ke perangkat, Fitur, Pasang APK, Penerusan audio, Rekaman, Seret/jatuhkan file

### Community 141 - "功能"
Cohesion: 0.33
Nodes (6): 功能, 安裝 APK, 推送檔案至裝置, 檔案, 錄影, 音訊轉送

### Community 142 - "畫面擷取"
Cohesion: 0.33
Nodes (6): 更改 bit-rate, 畫面擷取, 縮小尺寸, 裁切, 鎖定影像方向, 限制 FPS

### Community 143 - "test_cbuf.c"
Cohesion: 0.70
Nodes (4): main(), test_cbuf_empty(), test_cbuf_full(), test_cbuf_push_take()

### Community 144 - "Ponytail, lazy senior dev mode"
Cohesion: 0.40
Nodes (4): Before you write, graphify, Ponytail, lazy senior dev mode, The smallest complete change

### Community 146 - "Installation der App"
Cohesion: 0.40
Nodes (5): Installation der App, Linux, macOS, Windows, Zusammenfassung

### Community 147 - "Get the app"
Cohesion: 0.40
Nodes (5): Get the app, Linux, macOS, Summary, Windows

### Community 148 - "Koneksi"
Cohesion: 0.40
Nodes (5): Koneksi, Koneksi via SSH tunnel, Mulai otomatis pada koneksi perangkat, Multi-perangkat, Wireless

### Community 149 - "Ottieni l'app"
Cohesion: 0.40
Nodes (5): Linux, macOS, Ottieni l'app, Sommario, Windows

### Community 150 - "Conexão"
Cohesion: 0.40
Nodes (5): Conexão, Iniciar automaticamente quando dispositivo é conectado, Múltiplos dispositivos, Sem fio, Túnel SSH

### Community 151 - "Obter o app"
Cohesion: 0.40
Nodes (5): Linux, macOS, Obter o app, Sumário, Windows

### Community 152 - "Consigue la app"
Cohesion: 0.40
Nodes (5): Consigue la app, Linux, macOS, Resumen, Windows

### Community 153 - "Uygulamayı indirin"
Cohesion: 0.40
Nodes (5): Linux, macOS, Uygulamayı indirin, Windows, Özet

### Community 154 - "获取本程序"
Cohesion: 0.40
Nodes (5): Linux, macOS, Windows, 概要, 获取本程序

### Community 155 - "連線"
Cohesion: 0.40
Nodes (5): SSH tunnel, 多裝置, 無線, 裝置連結後自動啟動, 連線

### Community 156 - "輸入控制"
Cohesion: 0.40
Nodes (5): 文字輸入偏好, 旋轉裝置螢幕, 複製/貼上, 輸入控制, 重複輸入

### Community 159 - "Dapatkan aplikasinya"
Cohesion: 0.50
Nodes (4): Dapatkan aplikasinya, Linux, macOS, Windows

### Community 160 - "キャプチャ"
Cohesion: 0.50
Nodes (4): Buffering, v4l2loopback, キャプチャ, 録画

### Community 161 - "アプリの取得"
Cohesion: 0.50
Nodes (4): Linux, macOS, Windows, アプリの取得

### Community 162 - "下載/獲取軟體"
Cohesion: 0.50
Nodes (4): Linux, macOS, Windows, 下載/獲取軟體

### Community 166 - "Yakalama"
Cohesion: 0.67
Nodes (3): Kaydetme, v4l2loopback, Yakalama

## Knowledge Gaps
- **150 isolated node(s):** `AMETA_NONE`, `AMETA_ALT_ON`, `AMETA_ALT_LEFT_ON`, `AMETA_ALT_RIGHT_ON`, `AMETA_SHIFT_ON` (+145 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 954 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **39 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Input events injection` connect `Client` to `Device.java`?**
  _High betweenness centrality (0.401) - this node is a cross-community bridge._
- **Are the 51 inferred relationships involving `scrcpy()` (e.g. with `main()` and `sc_controller_destroy()`) actually correct?**
  _`scrcpy()` has 51 INFERRED edges - model-reasoned connections that need verification._
- **What connects `AMETA_NONE`, `AMETA_ALT_ON`, `AMETA_ALT_LEFT_ON` to the rest of the system?**
  _150 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `ControlMessage` be split into smaller, more focused modules?**
  _Cohesion score 0.05520941502249913 - nodes in this community are weakly interconnected._
- **Why does `scrcpy for developers` connect `Client` to `README.md`?**
  _High betweenness centrality (0.401) - this node is a cross-community bridge._
- **Should `cli.c` be split into smaller, more focused modules?**
  _Cohesion score 0.06153846153846154 - nodes in this community are weakly interconnected._
- **Should `test_str.c` be split into smaller, more focused modules?**
  _Cohesion score 0.06748911465892599 - nodes in this community are weakly interconnected._