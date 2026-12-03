#!/usr/bin/env bash
set -euo pipefail

APP_DIR="$HOME/.local/share/gobytego"
APP_FILE="$APP_DIR/musicmanager.py"
CONFIG_FILE="$HOME/.config/gobytego/musicmanager.json"

# ==========================================
# 1. INSTALL / UPDATE PYTHON SCRIPT
# ==========================================
mkdir -p "$APP_DIR"

cat << 'EOF' > "$APP_FILE"
import sys
import os
import re
import random
import urllib.request
import urllib.parse
import json
import subprocess
import glob
import shutil

from PyQt6.QtWidgets import (QApplication, QWidget, QVBoxLayout, QHBoxLayout, 
                             QTextEdit, QCheckBox, QLineEdit, QPushButton, 
                             QLabel, QDialog, QMessageBox, QFormLayout, 
                             QScrollArea, QGroupBox, QTabWidget, QFileDialog,
                             QListWidget, QListWidgetItem, QComboBox, QSplitter,
                             QAbstractItemView, QSlider, QTableWidget,
                             QTableWidgetItem, QHeaderView)
from PyQt6.QtGui import QPixmap, QIcon, QImage, QTransform, QKeySequence, QShortcut
from PyQt6.QtCore import Qt, QSize, QBuffer, QIODevice, QUrl
from PyQt6.QtMultimedia import QMediaPlayer, QAudioOutput

from mutagen.mp3 import MP3
from mutagen.id3 import ID3, APIC, TPE1, TALB, TYER, TRCK, TIT2, TCON, COMM

DEFAULT_TAB_ORDER = [
    "Music Player",
    "Downloader",
    "Playlist Manager",
    "Album Art Manager",
    "Tag Editor",
    "Settings"
]

# ==========================================
# DIALOG CLASSES
# ==========================================
class TracklistDialog(QDialog):
    def __init__(self, parent=None):
        super().__init__(parent)
        self.setWindowTitle("Paste Tracklist")
        self.resize(500, 400)
        self.tracklist = ""

        layout = QVBoxLayout(self)
        layout.addWidget(QLabel("Paste tracklist (Timestamp and Title):"))
        
        self.text_edit = QTextEdit()
        layout.addWidget(self.text_edit)

        btn_layout = QHBoxLayout()
        ok_btn = QPushButton("Split Tracks")
        ok_btn.clicked.connect(self.accept)
        btn_layout.addWidget(ok_btn)
        layout.addLayout(btn_layout)

    def accept(self):
        self.tracklist = self.text_edit.toPlainText().strip()
        super().accept()


class ProgressWindow(QDialog):
    """A terminal-like popup window to display live task progress."""
    def __init__(self, title="Task Progress", parent=None):
        super().__init__(parent)
        self.setWindowTitle(title)
        self.resize(700, 450)
        
        self.setWindowFlags(self.windowFlags() | Qt.WindowType.WindowStaysOnTopHint)
        
        layout = QVBoxLayout(self)
        
        self.console = QTextEdit()
        self.console.setReadOnly(True)
        self.console.setStyleSheet(
            "background-color: #1e1e1e; "
            "color: #cccccc; "
            "font-family: 'Courier New', Courier, monospace; "
            "font-size: 16px;"
        )
        layout.addWidget(self.console)
        
        self.btn_close = QPushButton("Close (Task Running...)")
        self.btn_close.setEnabled(False)
        self.btn_close.setMinimumHeight(40)
        self.btn_close.clicked.connect(self.accept)
        layout.addWidget(self.btn_close)

    def log(self, text):
        self.console.append(text)
        scrollbar = self.console.verticalScrollBar()
        scrollbar.setValue(scrollbar.maximum())
        QApplication.processEvents()

    def mark_done(self):
        self.btn_close.setText("Close")
        self.btn_close.setEnabled(True)
        self.log("\n--- Task Completed ---")


# ==========================================
# MAIN APPLICATION
# ==========================================
class DownloaderApp(QWidget):
    def __init__(self):
        super().__init__()
       
        self.setWindowTitle("GoByteGo Music Manager Ver 0.62")
        self.resize(1500, 860)
        
        # Download Directory
        self.save_dir = os.path.expanduser("~/Downloads/gobytego/Music")
        os.makedirs(self.save_dir, exist_ok=True)
        
        # Configuration Management
        self.config_dir = os.path.expanduser("~/.config/gobytego")
        self.config_path = os.path.join(self.config_dir, "musicmanager.json")
        self.settings = {
            "source_dir": os.path.expanduser("ENTER MUSIC PATH HERE"),
            "dap_dir": "ENTER DAP DRIVE PATH HERE",
            "backup_dir": "ENTER BACKUP DRIVE PATH HERE",
            "playlist_dir": os.path.expanduser("ENTER PLAYLIST PATH HERE"),
            "dap_music_prefix": "Music",
            "tab_order": list(DEFAULT_TAB_ORDER),
            "hidden_tabs": [],
            "player_volume": 80,
            "player_repeat": True,
            "player_queue": [],
            "player_current_index": -1,
            "player_position_ms": 0,
            "player_auto_play": False
        }
        self.load_config()
        
        self.selected_art_url = None
        self.art_buttons = []
        self.playlist_tracks_loaded = False
        self.library_item_map = {}

        # Album Art Tab State
        self.art_tab_loaded = False
        self.art_tab_raw_image = QImage()
        self.art_tab_rotation = 0
        self.art_tab_search_buttons = []

        # Tag Editor Tab State
        self.tag_tab_loaded = False

        # Music Player State & Multimedia Engine
        self.player_tab_loaded = False
        self.player_current_index = -1
        self.player_is_seeking = False
        self.pending_seek_ms = 0

        # Mini Player State
        self.is_mini_player = False
        self.normal_geometry = None

        saved_vol = max(0, min(100, int(self.settings.get("player_volume", 80))))
        self.media_player = QMediaPlayer(self)
        self.audio_output = QAudioOutput(self)
        self.audio_output.setVolume(saved_vol / 100.0)
        self.media_player.setAudioOutput(self.audio_output)

        self.media_player.positionChanged.connect(self.on_player_position_changed)
        self.media_player.durationChanged.connect(self.on_player_duration_changed)
        self.media_player.playbackStateChanged.connect(self.on_player_state_changed)
        self.media_player.mediaStatusChanged.connect(self.on_player_media_status_changed)
        
        self.setup_ui()
        self.restore_player_state()

    def load_config(self):
        if os.path.exists(self.config_path):
            try:
                with open(self.config_path, 'r') as f:
                    loaded_settings = json.load(f)
                    self.settings.update(loaded_settings)
            except Exception as e:
                print(f"Error loading config: {e}")

    def save_config(self):
        try:
            os.makedirs(self.config_dir, exist_ok=True)
            with open(self.config_path, 'w') as f:
                json.dump(self.settings, f, indent=4)
        except Exception as e:
            print(f"Error saving config: {e}")

    def closeEvent(self, event):
        """Persist current player queue, active index, playback position, repeat state, and volume on shutdown."""
        current_pos = max(0, int(self.media_player.position())) if self.player_current_index >= 0 else 0
        self.media_player.stop()
        self.settings["player_volume"] = self.slider_player_vol.value()
        self.settings["player_repeat"] = self.chk_player_repeat.isChecked()
        self.settings["player_auto_play"] = self.chk_player_autoplay.isChecked()
        self.settings["player_queue"] = [
            self.player_queue_list.item(i).data(Qt.ItemDataRole.UserRole)
            for i in range(self.player_queue_list.count())
            if self.player_queue_list.item(i).data(Qt.ItemDataRole.UserRole)
        ]
        self.settings["player_current_index"] = self.player_current_index
        self.settings["player_position_ms"] = current_pos
        self.save_config()
        event.accept()

    def restore_player_state(self):
        """Restore saved volume, repeat toggle, player queue, active track, and playback position on startup."""
        saved_vol = max(0, min(100, int(self.settings.get("player_volume", 80))))
        self.slider_player_vol.setValue(saved_vol)
        self.audio_output.setVolume(saved_vol / 100.0)
        self.chk_player_repeat.setChecked(bool(self.settings.get("player_repeat", True)))

        auto_play_on_start = bool(self.settings.get("player_auto_play", False))
        self.chk_player_autoplay.blockSignals(True)
        self.chk_player_autoplay.setChecked(auto_play_on_start)
        self.chk_player_autoplay.blockSignals(False)

        saved_queue = [
            p for p in self.settings.get("player_queue", [])
            if isinstance(p, str) and os.path.isfile(p)
        ]
        if saved_queue:
            self.add_paths_to_player_queue(saved_queue)
            saved_idx = int(self.settings.get("player_current_index", -1))
            saved_pos = max(0, int(self.settings.get("player_position_ms", 0)))
            if 0 <= saved_idx < self.player_queue_list.count():
                self.play_player_queue_index(saved_idx, auto_play=auto_play_on_start, seek_ms=saved_pos)

    def normalize_tab_order(self, order):
        valid = []
        seen = set()
        for name in (order or []):
            if name in DEFAULT_TAB_ORDER and name not in seen:
                valid.append(name)
                seen.add(name)
        for name in DEFAULT_TAB_ORDER:
            if name not in seen:
                valid.append(name)
                seen.add(name)
        return valid

    def setup_ui(self):
        self.main_layout = QVBoxLayout(self)

        # Create Tab Widget
        self.tabs = QTabWidget()
        self.main_layout.addWidget(self.tabs)

        # ==========================================
        # BUILD TAB 1: DOWNLOADER
        # ==========================================
        self.tab_dl = QWidget()
        dl_layout = QVBoxLayout(self.tab_dl)

        dl_layout.addWidget(QLabel("Paste URLs (one per line):"))
        self.url_input = QTextEdit()
        self.url_input.setMaximumHeight(150)
        dl_layout.addWidget(self.url_input)

        # Options
        self.chk_cookies = QCheckBox("Use Firefox Cookies (for age-restricted/private videos)")
        self.chk_tags = QCheckBox("Apply Custom ID3 Tags and Search High-Res Album Art")
        self.chk_tags.setChecked(True)
        self.chk_tags.stateChanged.connect(self.toggle_tags)
        dl_layout.addWidget(self.chk_cookies)
        dl_layout.addWidget(self.chk_tags)

        # Tagging Inputs Container
        self.tag_container = QWidget()
        tag_layout = QVBoxLayout(self.tag_container)
        tag_layout.setContentsMargins(0, 0, 0, 0)
        
        self.btn_autofill = QPushButton("Auto-Detect Info and Artwork from URL")
        self.btn_autofill.clicked.connect(self.auto_fill)
        tag_layout.addWidget(self.btn_autofill)
        
        form_layout = QFormLayout()
        self.in_artist = QLineEdit()
        self.in_album = QLineEdit()
        self.in_year = QLineEdit()
        self.in_genre = QLineEdit()
        
        form_layout.addRow("Artist:", self.in_artist)
        form_layout.addRow("Album:", self.in_album)
        form_layout.addRow("Year:", self.in_year)
        form_layout.addRow("Genre:", self.in_genre)
        tag_layout.addLayout(form_layout)

        # Artwork Selection Area
        tag_layout.addWidget(QLabel("Select Album Artwork:"))
        self.art_scroll = QScrollArea()
        self.art_scroll.setWidgetResizable(True)
        self.art_scroll.setFixedHeight(170)
        
        self.art_widget = QWidget()
        self.art_layout = QHBoxLayout(self.art_widget)
        self.art_layout.setAlignment(Qt.AlignmentFlag.AlignLeft)
        self.art_scroll.setWidget(self.art_widget)
        
        tag_layout.addWidget(self.art_scroll)
        self.tag_container.setEnabled(True)
        dl_layout.addWidget(self.tag_container)

        # Download Button
        self.btn_download = QPushButton("Download")
        self.btn_download.clicked.connect(self.start_process)
        self.btn_download.setMinimumHeight(40)
        dl_layout.addWidget(self.btn_download)

        # ==========================================
        # BUILD TAB 2: SETTINGS (FORMERLY LIBRARY MANAGEMENT)
        # ==========================================
        self.tab_lib = QWidget()
        lib_layout = QVBoxLayout(self.tab_lib)
        
        # --- Directory Settings Group ---
        dir_group = QGroupBox("Configured Directories")
        dir_layout = QFormLayout()
        
        # Source Dir
        self.in_src_dir = QLineEdit(self.settings.get("source_dir", ""))
        btn_browse_src = QPushButton("Browse")
        btn_browse_src.clicked.connect(self.browse_src)
        src_box = QHBoxLayout()
        src_box.addWidget(self.in_src_dir)
        src_box.addWidget(btn_browse_src)
        dir_layout.addRow("Source Library:", src_box)
        
        # DAP Dir
        self.in_dap_dir = QLineEdit(self.settings.get("dap_dir", ""))
        btn_browse_dap = QPushButton("Browse")
        btn_browse_dap.clicked.connect(self.browse_dap)
        dap_box = QHBoxLayout()
        dap_box.addWidget(self.in_dap_dir)
        dap_box.addWidget(btn_browse_dap)
        dir_layout.addRow("DAP Sync Dest:", dap_box)
        
        # Backup Dir
        self.in_bak_dir = QLineEdit(self.settings.get("backup_dir", ""))
        btn_browse_bak = QPushButton("Browse")
        btn_browse_bak.clicked.connect(self.browse_bak)
        bak_box = QHBoxLayout()
        bak_box.addWidget(self.in_bak_dir)
        bak_box.addWidget(btn_browse_bak)
        dir_layout.addRow("Backup Dest:", bak_box)

        # Local Playlist Dir
        self.in_playlist_dir = QLineEdit(self.settings.get("playlist_dir", ""))
        btn_browse_pl = QPushButton("Browse")
        btn_browse_pl.clicked.connect(self.browse_playlist_dir)
        pl_dir_box = QHBoxLayout()
        pl_dir_box.addWidget(self.in_playlist_dir)
        pl_dir_box.addWidget(btn_browse_pl)
        dir_layout.addRow("Local Playlist Dest:", pl_dir_box)
        
        dir_group.setLayout(dir_layout)
        lib_layout.addWidget(dir_group)
        
        # Connect text changes to auto-save
        self.in_src_dir.textChanged.connect(self.update_settings_from_ui)
        self.in_dap_dir.textChanged.connect(self.update_settings_from_ui)
        self.in_bak_dir.textChanged.connect(self.update_settings_from_ui)
        self.in_playlist_dir.textChanged.connect(self.update_settings_from_ui)

        # --- Playback Settings Group ---
        pb_group = QGroupBox("Playback Settings")
        pb_vbox = QVBoxLayout()
        self.chk_player_autoplay = QCheckBox("Auto-Play Saved Queue on Startup")
        self.chk_player_autoplay.setChecked(bool(self.settings.get("player_auto_play", False)))
        self.chk_player_autoplay.stateChanged.connect(self.on_autoplay_setting_changed)
        pb_vbox.addWidget(self.chk_player_autoplay)
        pb_group.setLayout(pb_vbox)
        lib_layout.addWidget(pb_group)

        # --- Middle Split: Library Tasks (Left) vs. Tab Order & Visibility (Right) ---
        settings_mid_hbox = QHBoxLayout()

        task_group = QGroupBox("Library Tasks")
        task_vbox = QVBoxLayout()
        
        self.btn_clean = QPushButton("Clean Filenames in Source Library")
        self.btn_clean.setMinimumHeight(42)
        self.btn_clean.clicked.connect(self.clean_library)
        
        self.btn_sync_dap = QPushButton("Sync to DAP")
        self.btn_sync_dap.setMinimumHeight(42)
        self.btn_sync_dap.clicked.connect(self.sync_to_dap)

        self.btn_sync_playlists = QPushButton("Sync Playlists to DAP")
        self.btn_sync_playlists.setMinimumHeight(42)
        self.btn_sync_playlists.clicked.connect(self.sync_playlists_to_dap)
        
        self.btn_sync_backup = QPushButton("Sync to Backup Drive")
        self.btn_sync_backup.setMinimumHeight(42)
        self.btn_sync_backup.clicked.connect(self.sync_to_backup)

        self.btn_fix_tracks = QPushButton("Fix Track Numbers from Filenames")
        self.btn_fix_tracks.setMinimumHeight(42)
        self.btn_fix_tracks.clicked.connect(self.fix_track_numbers)
        
        task_vbox.addWidget(self.btn_clean)
        task_vbox.addWidget(self.btn_sync_dap)
        task_vbox.addWidget(self.btn_sync_playlists)
        task_vbox.addWidget(self.btn_sync_backup)
        task_vbox.addWidget(self.btn_fix_tracks)
        task_vbox.addStretch()
        task_group.setLayout(task_vbox)

        # Tab Order & Visibility Group
        tab_order_group = QGroupBox("Tab Order and Visibility")
        tab_order_vbox = QVBoxLayout()

        self.tab_order_list = QListWidget()
        self.tab_order_list.setDragDropMode(QAbstractItemView.DragDropMode.InternalMove)
        self.tab_order_list.model().rowsMoved.connect(self.on_tab_order_changed)
        self.tab_order_list.itemChanged.connect(self.on_tab_order_changed)
        tab_order_vbox.addWidget(self.tab_order_list)

        tab_order_btns = QHBoxLayout()
        btn_tab_up = QPushButton("Move Up")
        btn_tab_up.clicked.connect(self.move_tab_order_up)

        btn_tab_down = QPushButton("Move Down")
        btn_tab_down.clicked.connect(self.move_tab_order_down)

        btn_tab_reset = QPushButton("Reset Default")
        btn_tab_reset.clicked.connect(self.reset_tab_order)

        tab_order_btns.addWidget(btn_tab_up)
        tab_order_btns.addWidget(btn_tab_down)
        tab_order_btns.addWidget(btn_tab_reset)
        tab_order_vbox.addLayout(tab_order_btns)

        tab_order_group.setLayout(tab_order_vbox)

        settings_mid_hbox.addWidget(task_group, stretch=3)
        settings_mid_hbox.addWidget(tab_order_group, stretch=2)
        lib_layout.addLayout(settings_mid_hbox)
        lib_layout.addStretch()

        # ==========================================
        # BUILD TAB 3: PLAYLIST MANAGER
        # ==========================================
        self.tab_pl = QWidget()
        pl_layout = QVBoxLayout(self.tab_pl)

        # Playlist Config Group
        pl_cfg_group = QGroupBox("Playlist Settings")
        pl_form = QFormLayout()

        self.in_pl_name = QLineEdit()
        self.in_pl_name.setPlaceholderText("e.g. Hardcore_Mix")
        pl_form.addRow("Playlist Name:", self.in_pl_name)

        self.combo_pl_dest = QComboBox()
        self.combo_pl_dest.addItems([
            "Local Playlist Dest (configured in Settings)",
            "DAP Card Root Directly (/run/media/...)"
        ])
        pl_form.addRow("Save Location:", self.combo_pl_dest)

        self.in_pl_dap_prefix = QLineEdit(self.settings.get("dap_music_prefix", "Music"))
        self.in_pl_dap_prefix.setToolTip("Top folder on the SD card (e.g. Music -> Music/Artist/Album/Track.mp3). Leave blank if artists sit on root.")
        self.in_pl_dap_prefix.textChanged.connect(self.update_settings_from_ui)
        pl_form.addRow("Card Music Folder:", self.in_pl_dap_prefix)

        pl_cfg_group.setLayout(pl_form)
        pl_layout.addWidget(pl_cfg_group)

        # Side-by-Side Splitter: Library Checklist (Left) vs. Ordered Queue (Right)
        splitter = QSplitter(Qt.Orientation.Horizontal)

        # --- Left Pane: Library Checklist ---
        left_widget = QWidget()
        left_layout = QVBoxLayout(left_widget)
        left_layout.setContentsMargins(0, 0, 4, 0)

        left_header = QHBoxLayout()
        left_header.addWidget(QLabel("<b>Library Tracks</b>"))
        btn_pl_refresh = QPushButton("Refresh")
        btn_pl_refresh.clicked.connect(self.load_playlist_songs)
        left_header.addWidget(btn_pl_refresh)
        left_layout.addLayout(left_header)

        self.in_pl_search = QLineEdit()
        self.in_pl_search.setPlaceholderText("Filter by artist, album, or song...")
        self.in_pl_search.textChanged.connect(self.filter_playlist_songs)
        left_layout.addWidget(self.in_pl_search)

        bulk_layout = QHBoxLayout()
        btn_select_visible = QPushButton("Check Visible")
        btn_select_visible.clicked.connect(lambda: self.toggle_visible_songs(True))
        btn_deselect_all = QPushButton("Uncheck All")
        btn_deselect_all.clicked.connect(lambda: self.toggle_visible_songs(False))
        self.chk_pl_checked_only = QCheckBox("Checked Only")
        self.chk_pl_checked_only.stateChanged.connect(self.filter_playlist_songs)

        bulk_layout.addWidget(btn_select_visible)
        bulk_layout.addWidget(btn_deselect_all)
        bulk_layout.addWidget(self.chk_pl_checked_only)
        left_layout.addLayout(bulk_layout)

        self.pl_song_list = QListWidget()
        self.pl_song_list.itemChanged.connect(self.on_playlist_item_changed)
        left_layout.addWidget(self.pl_song_list)

        splitter.addWidget(left_widget)

        # --- Right Pane: Selected Tracks Order Queue ---
        right_widget = QWidget()
        right_layout = QVBoxLayout(right_widget)
        right_layout.setContentsMargins(4, 0, 0, 0)

        right_header = QHBoxLayout()
        right_header.addWidget(QLabel("<b>Playlist Order</b>"))
        self.lbl_pl_count = QLabel("0 songs")
        self.lbl_pl_count.setAlignment(Qt.AlignmentFlag.AlignRight | Qt.AlignmentFlag.AlignVCenter)
        right_header.addWidget(self.lbl_pl_count)
        right_layout.addLayout(right_header)

        order_btn_layout = QHBoxLayout()
        self.btn_move_up = QPushButton("Move Up")
        self.btn_move_up.clicked.connect(self.move_queue_item_up)

        self.btn_move_down = QPushButton("Move Down")
        self.btn_move_down.clicked.connect(self.move_queue_item_down)

        self.btn_shuffle_queue = QPushButton("Shuffle")
        self.btn_shuffle_queue.clicked.connect(self.shuffle_queue)

        self.btn_remove_queue = QPushButton("Remove")
        self.btn_remove_queue.clicked.connect(self.remove_queue_item)

        self.btn_clear_queue = QPushButton("Clear Queue")
        self.btn_clear_queue.clicked.connect(self.clear_playlist_creator)

        order_btn_layout.addWidget(self.btn_move_up)
        order_btn_layout.addWidget(self.btn_move_down)
        order_btn_layout.addWidget(self.btn_shuffle_queue)
        order_btn_layout.addWidget(self.btn_remove_queue)
        order_btn_layout.addWidget(self.btn_clear_queue)
        right_layout.addLayout(order_btn_layout)

        self.pl_queue_list = QListWidget()
        self.pl_queue_list.setDragDropMode(QAbstractItemView.DragDropMode.InternalMove)
        right_layout.addWidget(self.pl_queue_list)

        splitter.addWidget(right_widget)
        splitter.setSizes([380, 460])
        pl_layout.addWidget(splitter, stretch=1)

        # Load, Queue to Playlist, Delete & Generate Buttons
        pl_action_layout = QHBoxLayout()
        self.btn_load_pl = QPushButton("Load Existing Playlist")
        self.btn_load_pl.setMinimumHeight(45)
        self.btn_load_pl.clicked.connect(self.load_existing_playlist)

        self.btn_queue_to_pl = QPushButton("Queue to Playlist")
        self.btn_queue_to_pl.setMinimumHeight(45)
        self.btn_queue_to_pl.clicked.connect(self.import_player_queue_to_playlist)

        self.btn_delete_pl = QPushButton("Delete Playlist")
        self.btn_delete_pl.setMinimumHeight(45)
        self.btn_delete_pl.clicked.connect(self.delete_existing_playlist)

        self.btn_create_pl = QPushButton("Generate M3U Playlist")
        self.btn_create_pl.setMinimumHeight(45)
        self.btn_create_pl.clicked.connect(self.generate_m3u_playlist)

        pl_action_layout.addWidget(self.btn_load_pl)
        pl_action_layout.addWidget(self.btn_queue_to_pl)
        pl_action_layout.addWidget(self.btn_delete_pl)
        pl_action_layout.addWidget(self.btn_create_pl)
        pl_layout.addLayout(pl_action_layout)

        # ==========================================
        # BUILD TAB 4: ALBUM ART MANAGER
        # ==========================================
        self.tab_art = QWidget()
        art_tab_layout = QVBoxLayout(self.tab_art)

        art_splitter = QSplitter(Qt.Orientation.Horizontal)

        # --- Left Pane: Album Folders ---
        art_left = QWidget()
        art_left_layout = QVBoxLayout(art_left)
        art_left_layout.setContentsMargins(0, 0, 4, 0)

        art_left_header = QHBoxLayout()
        art_left_header.addWidget(QLabel("<b>Album Folders</b>"))
        btn_art_refresh = QPushButton("Refresh")
        btn_art_refresh.clicked.connect(self.load_art_albums)
        art_left_header.addWidget(btn_art_refresh)
        art_left_layout.addLayout(art_left_header)

        self.in_art_filter = QLineEdit()
        self.in_art_filter.setPlaceholderText("Filter artist or album...")
        self.in_art_filter.textChanged.connect(self.filter_art_albums)
        art_left_layout.addWidget(self.in_art_filter)

        self.chk_art_missing_only = QCheckBox("Show Missing Art Only")
        self.chk_art_missing_only.stateChanged.connect(self.filter_art_albums)
        art_left_layout.addWidget(self.chk_art_missing_only)

        self.art_album_list = QListWidget()
        self.art_album_list.currentItemChanged.connect(self.on_art_album_selected)
        art_left_layout.addWidget(self.art_album_list)

        art_splitter.addWidget(art_left)

        # --- Right Pane: Preview, Search & Edit ---
        art_right = QWidget()
        art_right_layout = QVBoxLayout(art_right)
        art_right_layout.setContentsMargins(4, 0, 0, 0)

        # Side-by-Side Current vs New Preview
        preview_group = QGroupBox("Cover Preview")
        preview_hbox = QHBoxLayout()

        curr_vbox = QVBoxLayout()
        curr_lbl_title = QLabel("<b>Current Embedded</b>")
        curr_lbl_title.setAlignment(Qt.AlignmentFlag.AlignCenter)
        self.lbl_curr_art = QLabel("Select an album")
        self.lbl_curr_art.setFixedSize(160, 160)
        self.lbl_curr_art.setAlignment(Qt.AlignmentFlag.AlignCenter)
        self.lbl_curr_art.setStyleSheet("border: 1px solid #555; background-color: #222; color: #aaa;")
        self.lbl_curr_art_info = QLabel("-")
        self.lbl_curr_art_info.setAlignment(Qt.AlignmentFlag.AlignCenter)
        curr_vbox.addWidget(curr_lbl_title)
        curr_vbox.addWidget(self.lbl_curr_art, alignment=Qt.AlignmentFlag.AlignCenter)
        curr_vbox.addWidget(self.lbl_curr_art_info)

        new_vbox = QVBoxLayout()
        new_lbl_title = QLabel("<b>New / Edited Cover</b>")
        new_lbl_title.setAlignment(Qt.AlignmentFlag.AlignCenter)
        self.lbl_new_art = QLabel("No image loaded")
        self.lbl_new_art.setFixedSize(160, 160)
        self.lbl_new_art.setAlignment(Qt.AlignmentFlag.AlignCenter)
        self.lbl_new_art.setStyleSheet("border: 1px solid #555; background-color: #222; color: #aaa;")
        self.lbl_new_art_info = QLabel("-")
        self.lbl_new_art_info.setAlignment(Qt.AlignmentFlag.AlignCenter)
        new_vbox.addWidget(new_lbl_title)
        new_vbox.addWidget(self.lbl_new_art, alignment=Qt.AlignmentFlag.AlignCenter)
        new_vbox.addWidget(self.lbl_new_art_info)

        preview_hbox.addLayout(curr_vbox)
        preview_hbox.addLayout(new_vbox)
        preview_group.setLayout(preview_hbox)
        art_right_layout.addWidget(preview_group)

        # Search & Local Image Controls
        find_group = QGroupBox("Find or Load Artwork")
        find_vbox = QVBoxLayout()

        search_form = QFormLayout()
        self.in_art_search_artist = QLineEdit()
        self.in_art_search_album = QLineEdit()
        search_form.addRow("Artist:", self.in_art_search_artist)
        search_form.addRow("Album:", self.in_art_search_album)
        find_vbox.addLayout(search_form)

        find_btn_hbox = QHBoxLayout()
        self.btn_art_search = QPushButton("Search Online Art")
        self.btn_art_search.clicked.connect(self.search_album_art_online)

        self.btn_art_load_file = QPushButton("Load Local Image...")
        self.btn_art_load_file.clicked.connect(self.load_local_art_file)

        self.btn_art_use_current = QPushButton("Edit Current Art")
        self.btn_art_use_current.clicked.connect(self.copy_current_to_editor)

        find_btn_hbox.addWidget(self.btn_art_search)
        find_btn_hbox.addWidget(self.btn_art_load_file)
        find_btn_hbox.addWidget(self.btn_art_use_current)
        find_vbox.addLayout(find_btn_hbox)

        self.art_tab_scroll = QScrollArea()
        self.art_tab_scroll.setWidgetResizable(True)
        self.art_tab_scroll.setFixedHeight(125)
        self.art_tab_results_widget = QWidget()
        self.art_tab_results_layout = QHBoxLayout(self.art_tab_results_widget)
        self.art_tab_results_layout.setAlignment(Qt.AlignmentFlag.AlignLeft)
        self.art_tab_scroll.setWidget(self.art_tab_results_widget)
        find_vbox.addWidget(self.art_tab_scroll)

        find_group.setLayout(find_vbox)
        art_right_layout.addWidget(find_group)

        # Image Edit Controls
        edit_group = QGroupBox("Edit and Format Cover")
        edit_vbox = QVBoxLayout()

        edit_row1 = QHBoxLayout()
        self.chk_art_square = QCheckBox("Center Crop to Square")
        self.chk_art_square.setChecked(True)
        self.chk_art_square.stateChanged.connect(self.update_art_tab_preview)

        self.chk_art_grayscale = QCheckBox("Grayscale")
        self.chk_art_grayscale.stateChanged.connect(self.update_art_tab_preview)

        self.btn_art_rotate = QPushButton("Rotate 90° CW")
        self.btn_art_rotate.clicked.connect(self.rotate_art_tab_image)

        edit_row1.addWidget(self.chk_art_square)
        edit_row1.addWidget(self.chk_art_grayscale)
        edit_row1.addWidget(self.btn_art_rotate)
        edit_vbox.addLayout(edit_row1)

        edit_row2 = QHBoxLayout()
        edit_row2.addWidget(QLabel("Target Size:"))
        self.combo_art_size = QComboBox()
        self.combo_art_size.addItems([
            "500x500 (DAP Standard)",
            "800x800 (High Res)",
            "1000x1000 (Max Res)",
            "Original (Keep Size)"
        ])
        self.combo_art_size.currentIndexChanged.connect(self.update_art_tab_preview)
        edit_row2.addWidget(self.combo_art_size)
        edit_vbox.addLayout(edit_row2)

        edit_group.setLayout(edit_vbox)
        art_right_layout.addWidget(edit_group)

        # Apply / Remove Buttons
        apply_hbox = QHBoxLayout()
        self.btn_art_embed = QPushButton("Embed Cover into Album Tracks")
        self.btn_art_embed.setMinimumHeight(45)
        self.btn_art_embed.clicked.connect(self.embed_art_to_selected_album)

        self.btn_art_strip = QPushButton("Remove Art")
        self.btn_art_strip.setMinimumHeight(45)
        self.btn_art_strip.setFixedWidth(115)
        self.btn_art_strip.clicked.connect(self.remove_art_from_selected_album)

        apply_hbox.addWidget(self.btn_art_embed)
        apply_hbox.addWidget(self.btn_art_strip)
        art_right_layout.addLayout(apply_hbox)

        art_splitter.addWidget(art_right)
        art_splitter.setSizes([310, 530])
        art_tab_layout.addWidget(art_splitter)

        # ==========================================
        # BUILD TAB 5: TAG EDITOR
        # ==========================================
        self.tab_tags = QWidget()
        tag_tab_layout = QVBoxLayout(self.tab_tags)

        tag_splitter = QSplitter(Qt.Orientation.Horizontal)

        # --- Left Pane: Album Folders ---
        tag_left = QWidget()
        tag_left_layout = QVBoxLayout(tag_left)
        tag_left_layout.setContentsMargins(0, 0, 4, 0)

        tag_left_header = QHBoxLayout()
        tag_left_header.addWidget(QLabel("<b>Album Folders</b>"))
        btn_tag_refresh = QPushButton("Refresh")
        btn_tag_refresh.clicked.connect(self.load_tag_albums)
        tag_left_header.addWidget(btn_tag_refresh)
        tag_left_layout.addLayout(tag_left_header)

        self.in_tag_filter = QLineEdit()
        self.in_tag_filter.setPlaceholderText("Filter artist or album...")
        self.in_tag_filter.textChanged.connect(self.filter_tag_albums)
        tag_left_layout.addWidget(self.in_tag_filter)

        self.tag_album_list = QListWidget()
        self.tag_album_list.currentItemChanged.connect(self.on_tag_album_selected)
        tag_left_layout.addWidget(self.tag_album_list)

        tag_splitter.addWidget(tag_left)

        # --- Right Pane: Album-Wide Fields & Track Table ---
        tag_right = QWidget()
        tag_right_layout = QVBoxLayout(tag_right)
        tag_right_layout.setContentsMargins(4, 0, 0, 0)

        album_meta_group = QGroupBox("Album-Wide ID3 Tags")
        album_meta_form = QFormLayout()

        self.in_te_artist = QLineEdit()
        self.in_te_album = QLineEdit()
        self.in_te_year = QLineEdit()
        self.in_te_genre = QLineEdit()

        album_meta_form.addRow("Artist:", self.in_te_artist)
        album_meta_form.addRow("Album:", self.in_te_album)
        album_meta_form.addRow("Year:", self.in_te_year)
        album_meta_form.addRow("Genre:", self.in_te_genre)
        album_meta_group.setLayout(album_meta_form)
        tag_right_layout.addWidget(album_meta_group)

        # Track Table Helpers
        track_tools_hbox = QHBoxLayout()
        btn_te_from_files = QPushButton("Fill Titles and Track #s from Filenames")
        btn_te_from_files.clicked.connect(self.fill_tag_table_from_filenames)

        btn_te_seq_num = QPushButton("Sequential Number Tracks (01, 02...)")
        btn_te_seq_num.clicked.connect(self.sequential_number_tag_table)

        btn_te_title_case = QPushButton("Title Case All Titles")
        btn_te_title_case.clicked.connect(self.title_case_tag_table)

        track_tools_hbox.addWidget(btn_te_from_files)
        track_tools_hbox.addWidget(btn_te_seq_num)
        track_tools_hbox.addWidget(btn_te_title_case)
        tag_right_layout.addLayout(track_tools_hbox)

        # Track Editing Table
        self.tag_track_table = QTableWidget(0, 3)
        self.tag_track_table.setHorizontalHeaderLabels(["Track #", "Song Title", "Filename"])
        header = self.tag_track_table.horizontalHeader()
        header.setSectionResizeMode(0, QHeaderView.ResizeMode.ResizeToContents)
        header.setSectionResizeMode(1, QHeaderView.ResizeMode.Stretch)
        header.setSectionResizeMode(2, QHeaderView.ResizeMode.Stretch)
        self.tag_track_table.verticalHeader().setVisible(False)
        tag_right_layout.addWidget(self.tag_track_table, stretch=1)

        # Save Options & Apply Button
        save_tag_hbox = QHBoxLayout()
        self.chk_te_rename_files = QCheckBox("Also rename filenames to '## - Title.mp3'")
        self.chk_te_rename_files.setChecked(False)
        save_tag_hbox.addWidget(self.chk_te_rename_files)
        tag_right_layout.addLayout(save_tag_hbox)

        self.btn_te_save = QPushButton("Save All Tags to Album")
        self.btn_te_save.setMinimumHeight(45)
        self.btn_te_save.clicked.connect(self.save_album_tags)
        tag_right_layout.addWidget(self.btn_te_save)

        tag_splitter.addWidget(tag_right)
        tag_splitter.setSizes([400, 400])
        tag_tab_layout.addWidget(tag_splitter)

        # ==========================================
        # BUILD TAB 6: MUSIC PLAYER
        # ==========================================
        self.tab_player = QWidget()
        player_tab_layout = QVBoxLayout(self.tab_player)

        player_splitter = QSplitter(Qt.Orientation.Horizontal)

        # --- Left Pane: Library / Saved Playlists Browser ---
        pl_browser_widget = QWidget()
        pl_browser_layout = QVBoxLayout(pl_browser_widget)
        pl_browser_layout.setContentsMargins(0, 0, 4, 0)

        browser_top = QHBoxLayout()
        self.combo_player_source = QComboBox()
        self.combo_player_source.addItems([
            "Library Tracks",
            "Saved M3U Playlists"
        ])
        self.combo_player_source.currentIndexChanged.connect(self.load_player_browser)

        btn_player_refresh = QPushButton("Refresh")
        btn_player_refresh.clicked.connect(self.load_player_browser)

        browser_top.addWidget(self.combo_player_source)
        browser_top.addWidget(btn_player_refresh)
        pl_browser_layout.addLayout(browser_top)

        self.in_player_search = QLineEdit()
        self.in_player_search.setPlaceholderText("Filter tracks or playlists...")
        self.in_player_search.textChanged.connect(self.filter_player_browser)
        pl_browser_layout.addWidget(self.in_player_search)

        self.player_browser_list = QListWidget()
        self.player_browser_list.setSelectionMode(QAbstractItemView.SelectionMode.ExtendedSelection)
        self.player_browser_list.itemDoubleClicked.connect(self.on_player_browser_double_clicked)
        pl_browser_layout.addWidget(self.player_browser_list)

        browser_actions = QHBoxLayout()
        btn_player_play_sel = QPushButton("Play Selected")
        btn_player_play_sel.clicked.connect(self.play_selected_browser_items)

        btn_player_queue_sel = QPushButton("Add to Queue")
        btn_player_queue_sel.clicked.connect(self.enqueue_selected_browser_items)

        browser_actions.addWidget(btn_player_play_sel)
        browser_actions.addWidget(btn_player_queue_sel)
        pl_browser_layout.addLayout(browser_actions)

        player_splitter.addWidget(pl_browser_widget)

        # --- Right Pane: Now Playing & Up Next Queue ---
        now_playing_widget = QWidget()
        self.np_layout = QVBoxLayout(now_playing_widget)
        self.np_layout.setContentsMargins(4, 0, 0, 0)

        self.np_group = QGroupBox("Now Playing")
        np_vbox = QVBoxLayout()

        np_info_hbox = QHBoxLayout()
        self.lbl_player_art = QLabel("No Cover")
        self.lbl_player_art.setFixedSize(200, 200)
        self.lbl_player_art.setAlignment(Qt.AlignmentFlag.AlignCenter)
        self.lbl_player_art.setStyleSheet("border: 1px solid #555; background-color: #222; color: #aaa;")
        np_info_hbox.addWidget(self.lbl_player_art)

        meta_vbox = QVBoxLayout()
        self.lbl_player_title = QLabel("<b>Song:</b> Nothing Playing")
        self.lbl_player_title.setWordWrap(True)
        self.lbl_player_title.setStyleSheet("font-size: 18px;")

        self.lbl_player_artist = QLabel("<b>Artist:</b> -")
        self.lbl_player_artist.setWordWrap(True)
        self.lbl_player_artist.setStyleSheet("font-size: 16px;")

        self.lbl_player_album = QLabel("<b>Album:</b> -")
        self.lbl_player_album.setWordWrap(True)
        self.lbl_player_album.setStyleSheet("font-size: 16px;")

        self.lbl_player_file_info = QLabel("<b>File:</b> -")
        self.lbl_player_file_info.setWordWrap(True)
        self.lbl_player_file_info.setStyleSheet("color: gray; font-size: 16px;")

        meta_vbox.addWidget(self.lbl_player_title)
        meta_vbox.addWidget(self.lbl_player_artist)
        meta_vbox.addWidget(self.lbl_player_album)
        meta_vbox.addWidget(self.lbl_player_file_info)
        meta_vbox.addStretch()
        np_info_hbox.addLayout(meta_vbox, stretch=1)
        np_vbox.addLayout(np_info_hbox)

        # Seek Bar & Timestamps
        seek_hbox = QHBoxLayout()
        self.lbl_player_elapsed = QLabel("00:00")
        self.slider_player_seek = QSlider(Qt.Orientation.Horizontal)
        self.slider_player_seek.setRange(0, 0)
        self.slider_player_seek.sliderPressed.connect(self.on_seek_pressed)
        self.slider_player_seek.sliderReleased.connect(self.on_seek_released)
        self.slider_player_seek.sliderMoved.connect(self.on_seek_moved)
        self.lbl_player_duration = QLabel("00:00")

        seek_hbox.addWidget(self.lbl_player_elapsed)
        seek_hbox.addWidget(self.slider_player_seek)
        seek_hbox.addWidget(self.lbl_player_duration)
        np_vbox.addLayout(seek_hbox)

        # Transport Buttons
        transport_hbox = QHBoxLayout()
        self.btn_player_prev = QPushButton("Prev")
        self.btn_player_prev.setMinimumHeight(38)
        self.btn_player_prev.setToolTip("Previous Track (Left Arrow)")
        self.btn_player_prev.clicked.connect(self.player_prev_track)

        self.btn_player_play_pause = QPushButton("Play")
        self.btn_player_play_pause.setMinimumHeight(38)
        self.btn_player_play_pause.setToolTip("Play / Pause (Space)")
        self.btn_player_play_pause.clicked.connect(self.player_toggle_play_pause)

        self.btn_player_stop = QPushButton("Stop")
        self.btn_player_stop.setMinimumHeight(38)
        self.btn_player_stop.clicked.connect(self.player_stop)

        self.btn_player_next = QPushButton("Next")
        self.btn_player_next.setMinimumHeight(38)
        self.btn_player_next.setToolTip("Next Track (Right Arrow)")
        self.btn_player_next.clicked.connect(self.player_next_track)

        transport_hbox.addWidget(self.btn_player_prev)
        transport_hbox.addWidget(self.btn_player_play_pause)
        transport_hbox.addWidget(self.btn_player_stop)
        transport_hbox.addWidget(self.btn_player_next)
        np_vbox.addLayout(transport_hbox)

        # Volume & Repeat Row
        vol_hbox = QHBoxLayout()
        self.chk_player_repeat = QCheckBox("Repeat All")
        self.chk_player_repeat.setChecked(True)
        vol_hbox.addWidget(self.chk_player_repeat)

        self.btn_mini_player = QPushButton("Mini Player")
        self.btn_mini_player.setToolTip("Toggle Mini Player Mode (Ctrl+M)")
        self.btn_mini_player.clicked.connect(self.toggle_mini_player)
        vol_hbox.addWidget(self.btn_mini_player)

        vol_hbox.addStretch()
        self.lbl_player_vol = QLabel("Volume:")
        self.lbl_player_vol.setToolTip("Volume Up/Down (+ / -), Mute (M)")
        vol_hbox.addWidget(self.lbl_player_vol)
        self.slider_player_vol = QSlider(Qt.Orientation.Horizontal)
        self.slider_player_vol.setRange(0, 100)
        self.slider_player_vol.setValue(80)
        self.slider_player_vol.setFixedWidth(130)
        self.slider_player_vol.setToolTip("Volume Up/Down (+ / -), Mute (M)")
        self.slider_player_vol.valueChanged.connect(self.on_volume_changed)
        vol_hbox.addWidget(self.slider_player_vol)
        np_vbox.addLayout(vol_hbox)

        # Compact Keyboard Shortcut Legend
        self.lbl_player_shortcuts = QLabel(
            "Shortcuts: Space (Play/Pause)  •  ← / → (Prev/Next)  •  ↑ / ↓ (Queue)  •  Enter (Play)  •  + / - (Vol)  •  M (Mute)  •  Ctrl+M (Mini)"
        )
        self.lbl_player_shortcuts.setWordWrap(True)
        self.lbl_player_shortcuts.setAlignment(Qt.AlignmentFlag.AlignCenter)
        self.lbl_player_shortcuts.setStyleSheet("color: gray; font-size: 14px; margin-top: 2px;")
        np_vbox.addWidget(self.lbl_player_shortcuts)

        self.np_group.setLayout(np_vbox)
        self.np_layout.addWidget(self.np_group)

        # Up Next Queue Header & Controls
        q_header = QHBoxLayout()
        q_header.addWidget(QLabel("<b>Up Next Queue</b>"))
        btn_q_shuffle = QPushButton("Shuffle")
        btn_q_shuffle.clicked.connect(self.player_shuffle_queue)
        btn_q_remove = QPushButton("Remove")
        btn_q_remove.clicked.connect(self.player_remove_selected)
        btn_q_clear = QPushButton("Clear")
        btn_q_clear.clicked.connect(self.player_clear_queue)

        q_header.addWidget(btn_q_shuffle)
        q_header.addWidget(btn_q_remove)
        q_header.addWidget(btn_q_clear)
        self.np_layout.addLayout(q_header)

        self.player_queue_list = QListWidget()
        self.player_queue_list.itemDoubleClicked.connect(self.on_player_queue_double_clicked)
        self.np_layout.addWidget(self.player_queue_list, stretch=1)

        player_splitter.addWidget(now_playing_widget)
        player_splitter.setSizes([380, 480])
        player_tab_layout.addWidget(player_splitter)
        self.setup_player_shortcuts()

        # ==========================================
        # REGISTER TABS IN CONFIGURED ORDER
        # ==========================================
        self.tab_widgets = {
            "Music Player": self.tab_player,
            "Downloader": self.tab_dl,
            "Playlist Manager": self.tab_pl,
            "Album Art Manager": self.tab_art,
            "Tag Editor": self.tab_tags,
            "Settings": self.tab_lib
        }

        ordered_names = self.normalize_tab_order(self.settings.get("tab_order"))
        self.settings["tab_order"] = ordered_names

        hidden_tabs = {
            name for name in self.settings.get("hidden_tabs", [])
            if name in DEFAULT_TAB_ORDER and name != "Settings"
        }
        self.settings["hidden_tabs"] = sorted(hidden_tabs)

        self.tab_order_list.blockSignals(True)
        for name in ordered_names:
            if name not in hidden_tabs:
                self.tabs.addTab(self.tab_widgets[name], name)
            self.tab_order_list.addItem(self.create_tab_order_item(name, hidden_tabs))
        self.tab_order_list.blockSignals(False)

        self.tabs.currentChanged.connect(self.on_tab_changed)

        # ==========================================
        # SHARED BOTTOM AREA
        # ==========================================
        self.bottom_bar_widget = QWidget()
        bottom_layout = QHBoxLayout(self.bottom_bar_widget)
        bottom_layout.setContentsMargins(0, 0, 0, 0)
        
        self.lbl_status = QLabel("Ready")
        self.lbl_status.setWordWrap(True)
        self.lbl_status.setStyleSheet("color: gray;")
        
        self.btn_exit = QPushButton("Exit")
        self.btn_exit.clicked.connect(self.close)
        self.btn_exit.setMinimumHeight(40)
        self.btn_exit.setFixedWidth(100)
        
        bottom_layout.addWidget(self.lbl_status)
        bottom_layout.addWidget(self.btn_exit)
        
        self.main_layout.addWidget(self.bottom_bar_widget)

        # Trigger initial lazy-load for whichever tab starts at index 0
        self.on_tab_changed(self.tabs.currentIndex())

    # ==========================================
    # TAB ORDER & VISIBILITY MANAGEMENT METHODS (SETTINGS TAB)
    # ==========================================
    def on_autoplay_setting_changed(self, state):
        self.settings["player_auto_play"] = (state == Qt.CheckState.Checked.value)
        self.save_config()

    def create_tab_order_item(self, name, hidden_tabs):
        item = QListWidgetItem(name)
        if name == "Settings":
            item.setFlags(item.flags() & ~Qt.ItemFlag.ItemIsUserCheckable)
            item.setCheckState(Qt.CheckState.Checked)
            item.setToolTip("Settings tab cannot be hidden")
        else:
            item.setFlags(item.flags() | Qt.ItemFlag.ItemIsUserCheckable)
            state = Qt.CheckState.Unchecked if name in hidden_tabs else Qt.CheckState.Checked
            item.setCheckState(state)
        return item

    def apply_tab_order_from_list(self):
        new_order = []
        hidden_tabs = set()

        for i in range(self.tab_order_list.count()):
            item = self.tab_order_list.item(i)
            name = item.text()
            new_order.append(name)
            if name != "Settings" and item.checkState() == Qt.CheckState.Unchecked:
                hidden_tabs.add(name)

        new_order = self.normalize_tab_order(new_order)
        self.settings["tab_order"] = new_order
        self.settings["hidden_tabs"] = sorted(hidden_tabs)
        self.save_config()

        active_widget = self.tabs.currentWidget()
        self.tabs.blockSignals(True)
        while self.tabs.count() > 0:
            self.tabs.removeTab(0)
        for name in new_order:
            if name not in hidden_tabs:
                self.tabs.addTab(self.tab_widgets[name], name)

        if active_widget and self.tabs.indexOf(active_widget) != -1:
            self.tabs.setCurrentWidget(active_widget)
        elif self.tabs.indexOf(self.tab_lib) != -1:
            self.tabs.setCurrentWidget(self.tab_lib)
        self.tabs.blockSignals(False)

    def on_tab_order_changed(self, *args):
        self.apply_tab_order_from_list()

    def move_tab_order_up(self):
        row = self.tab_order_list.currentRow()
        if row > 0:
            item = self.tab_order_list.takeItem(row)
            self.tab_order_list.insertItem(row - 1, item)
            self.tab_order_list.setCurrentRow(row - 1)
            self.apply_tab_order_from_list()

    def move_tab_order_down(self):
        row = self.tab_order_list.currentRow()
        if 0 <= row < self.tab_order_list.count() - 1:
            item = self.tab_order_list.takeItem(row)
            self.tab_order_list.insertItem(row + 1, item)
            self.tab_order_list.setCurrentRow(row + 1)
            self.apply_tab_order_from_list()

    def reset_tab_order(self):
        self.tab_order_list.blockSignals(True)
        self.tab_order_list.clear()
        for name in DEFAULT_TAB_ORDER:
            self.tab_order_list.addItem(self.create_tab_order_item(name, set()))
        self.tab_order_list.blockSignals(False)
        self.apply_tab_order_from_list()
        self.log("Tab order and visibility reset to default.")

    # ==========================================
    # SHARED IMAGE FETCHING HELPER
    # ==========================================
    def fetch_pixmap_from_url(self, img_url, headers, timeout=8):
        """Download image bytes and return a valid QPixmap, converting YouTube WebP URLs to JPG if needed."""
        candidates = [img_url]
        if "ytimg.com" in img_url and ".webp" in img_url:
            jpg_alt = img_url.replace("/vi_webp/", "/vi/").replace(".webp", ".jpg")
            candidates.append(jpg_alt)
            if "maxresdefault.jpg" in jpg_alt:
                candidates.append(jpg_alt.replace("maxresdefault.jpg", "hqdefault.jpg"))

        for candidate in candidates:
            try:
                req = urllib.request.Request(candidate, headers=headers)
                with urllib.request.urlopen(req, timeout=timeout) as resp:
                    raw = resp.read()
                pix = QPixmap()
                if pix.loadFromData(raw) and not pix.isNull() and pix.width() > 0:
                    return pix, candidate
            except Exception:
                continue
        return None, img_url

    # ==========================================
    # TAB SWITCH HANDLER
    # ==========================================
    def on_tab_changed(self, index):
        current = self.tabs.widget(index)
        if hasattr(self, "tab_pl") and current == self.tab_pl and not self.playlist_tracks_loaded:
            self.load_playlist_songs()
        elif hasattr(self, "tab_art") and current == self.tab_art and not self.art_tab_loaded:
            self.load_art_albums()
        elif hasattr(self, "tab_tags") and current == self.tab_tags and not self.tag_tab_loaded:
            self.load_tag_albums()
        elif hasattr(self, "tab_player") and current == self.tab_player and not self.player_tab_loaded:
            self.load_player_browser()

    # ==========================================
    # TAG EDITOR METHODS
    # ==========================================
    def load_tag_albums(self):
        src_dir = self.settings.get("source_dir", "").strip()
        self.tag_album_list.blockSignals(True)
        self.tag_album_list.clear()

        if not src_dir or not os.path.isdir(src_dir):
            self.tag_album_list.blockSignals(False)
            self.log(f"Source library not found: {src_dir}")
            return

        entries = []
        for root, _, files in os.walk(src_dir):
            mp3s = [f for f in files if f.lower().endswith(".mp3")]
            if mp3s:
                rel_dir = os.path.relpath(root, src_dir)
                entries.append((rel_dir, root, len(mp3s)))

        entries.sort(key=lambda x: x[0].lower())
        for rel_dir, full_dir, count in entries:
            item = QListWidgetItem(f"{rel_dir} ({count})")
            item.setData(Qt.ItemDataRole.UserRole, full_dir)
            item.setData(Qt.ItemDataRole.UserRole + 1, rel_dir)
            self.tag_album_list.addItem(item)

        self.tag_album_list.blockSignals(False)
        self.tag_tab_loaded = True
        self.filter_tag_albums()
        self.log(f"Tag Editor loaded {len(entries)} album folder(s).")

    def filter_tag_albums(self, *args):
        query = self.in_tag_filter.text().strip().lower()
        for i in range(self.tag_album_list.count()):
            item = self.tag_album_list.item(i)
            rel_dir = (item.data(Qt.ItemDataRole.UserRole + 1) or "").lower()
            item.setHidden(query not in rel_dir)

    def on_tag_album_selected(self, current, previous):
        if not current:
            return
        folder_path = current.data(Qt.ItemDataRole.UserRole)
        rel_dir = current.data(Qt.ItemDataRole.UserRole + 1) or ""

        mp3_files = sorted([
            f for f in os.listdir(folder_path)
            if f.lower().endswith(".mp3")
        ], key=str.lower)

        parts = rel_dir.replace("\\", "/").split("/")
        guess_artist = parts[0] if len(parts) >= 2 else ""
        guess_album = parts[-1] if parts else ""
        found_artist = ""
        found_album = ""
        found_year = ""
        found_genre = ""

        self.tag_track_table.setRowCount(0)

        for idx, fname in enumerate(mp3_files):
            full_path = os.path.join(folder_path, fname)
            trck_str = ""
            tit2_str = ""

            try:
                audio = MP3(full_path, ID3=ID3)
                if audio.tags:
                    if not found_artist and "TPE1" in audio.tags and audio.tags["TPE1"].text:
                        found_artist = str(audio.tags["TPE1"].text[0])
                    if not found_album and "TALB" in audio.tags and audio.tags["TALB"].text:
                        found_album = str(audio.tags["TALB"].text[0])
                    if not found_year and "TYER" in audio.tags and audio.tags["TYER"].text:
                        found_year = str(audio.tags["TYER"].text[0])
                    elif not found_year and "TDRC" in audio.tags and audio.tags["TDRC"].text:
                        found_year = str(audio.tags["TDRC"].text[0])[:4]
                    if not found_genre and "TCON" in audio.tags and audio.tags["TCON"].text:
                        found_genre = str(audio.tags["TCON"].text[0])

                    if "TRCK" in audio.tags and audio.tags["TRCK"].text:
                        trck_str = str(audio.tags["TRCK"].text[0]).split("/")[0]
                    if "TIT2" in audio.tags and audio.tags["TIT2"].text:
                        tit2_str = str(audio.tags["TIT2"].text[0])
            except Exception:
                pass

            if not trck_str:
                m = re.match(r'^(\d+)', fname)
                trck_str = m.group(1).zfill(2) if m else f"{idx + 1:02d}"

            if not tit2_str:
                m_title = re.match(r'^\d+\s*-\s*(.+)\.mp3$', fname, re.IGNORECASE)
                tit2_str = m_title.group(1) if m_title else os.path.splitext(fname)[0]

            row = self.tag_track_table.rowCount()
            self.tag_track_table.insertRow(row)

            trck_item = QTableWidgetItem(trck_str)
            trck_item.setTextAlignment(Qt.AlignmentFlag.AlignCenter)

            title_item = QTableWidgetItem(tit2_str)

            file_item = QTableWidgetItem(fname)
            file_item.setFlags(file_item.flags() & ~Qt.ItemFlag.ItemIsEditable)
            file_item.setData(Qt.ItemDataRole.UserRole, full_path)

            self.tag_track_table.setItem(row, 0, trck_item)
            self.tag_track_table.setItem(row, 1, title_item)
            self.tag_track_table.setItem(row, 2, file_item)

        self.in_te_artist.setText(found_artist or guess_artist)
        self.in_te_album.setText(found_album or guess_album)
        self.in_te_year.setText(found_year)
        self.in_te_genre.setText(found_genre)

    def fill_tag_table_from_filenames(self):
        rows = self.tag_track_table.rowCount()
        if rows == 0:
            return
        for r in range(rows):
            fname = self.tag_track_table.item(r, 2).text()
            m = re.match(r'^(\d+)\s*-\s*(.+)\.mp3$', fname, re.IGNORECASE)
            if m:
                trck = str(int(m.group(1))).zfill(2)
                title = m.group(2).strip()
            else:
                m_num = re.match(r'^(\d+)', fname)
                trck = str(int(m_num.group(1))).zfill(2) if m_num else f"{r + 1:02d}"
                title = re.sub(r'^\d+[\s._-]*', '', os.path.splitext(fname)[0]).strip()
            self.tag_track_table.item(r, 0).setText(trck)
            self.tag_track_table.item(r, 1).setText(title)
        self.log("Populated track numbers and titles from filenames.")

    def sequential_number_tag_table(self):
        rows = self.tag_track_table.rowCount()
        if rows == 0:
            return
        for r in range(rows):
            trck_item = self.tag_track_table.item(r, 0)
            if trck_item:
                trck_item.setText(f"{r + 1:02d}")
        self.log(f"Sequentially numbered {rows} track(s) (01..{rows:02d}).")

    def title_case_tag_table(self):
        rows = self.tag_track_table.rowCount()
        for r in range(rows):
            item = self.tag_track_table.item(r, 1)
            if item:
                item.setText(item.text().title())

    def save_album_tags(self):
        rows = self.tag_track_table.rowCount()
        if rows == 0:
            QMessageBox.warning(self, "No Album Loaded", "Select an album folder on the left first.")
            return

        artist = self.in_te_artist.text().strip()
        album = self.in_te_album.text().strip()
        year = self.in_te_year.text().strip()
        genre = self.in_te_genre.text().strip()
        rename_files = self.chk_te_rename_files.isChecked()

        saved_count = 0
        renamed_count = 0

        for r in range(rows):
            trck_raw = self.tag_track_table.item(r, 0).text().strip()
            title = self.tag_track_table.item(r, 1).text().strip()
            file_item = self.tag_track_table.item(r, 2)
            file_path = file_item.data(Qt.ItemDataRole.UserRole)

            if not file_path or not os.path.isfile(file_path):
                continue

            trck_clean = str(int(trck_raw)).zfill(2) if trck_raw.isdigit() else trck_raw

            try:
                audio = MP3(file_path, ID3=ID3)
                if audio.tags is None:
                    audio.add_tags()

                audio.tags.delall("COMM")
                audio.tags.delall("TDRC")

                audio.tags.delall("TPE1")
                if artist:
                    audio.tags.add(TPE1(encoding=3, text=artist))

                audio.tags.delall("TALB")
                if album:
                    audio.tags.add(TALB(encoding=3, text=album))

                audio.tags.delall("TYER")
                if year:
                    audio.tags.add(TYER(encoding=3, text=year))

                audio.tags.delall("TCON")
                if genre:
                    audio.tags.add(TCON(encoding=3, text=genre))

                audio.tags.delall("TRCK")
                if trck_clean:
                    audio.tags.add(TRCK(encoding=3, text=trck_clean))

                audio.tags.delall("TIT2")
                if title:
                    audio.tags.add(TIT2(encoding=3, text=title))

                audio.save(v2_version=3)
                saved_count += 1

                if rename_files and title:
                    folder = os.path.dirname(file_path)
                    prefix_num = trck_clean if trck_clean else f"{r + 1:02d}"
                    raw_new_name = f"{prefix_num} - {title}.mp3"
                    clean_new_name = self.clean_name(raw_new_name, is_file=True)
                    new_path = os.path.join(folder, clean_new_name)
                    if os.path.abspath(new_path) != os.path.abspath(file_path) and not os.path.exists(new_path):
                        os.rename(file_path, new_path)
                        file_item.setText(clean_new_name)
                        file_item.setData(Qt.ItemDataRole.UserRole, new_path)
                        renamed_count += 1

            except Exception as e:
                self.log(f"Error tagging {os.path.basename(file_path)}: {e}")

        if renamed_count > 0:
            self.playlist_tracks_loaded = False
            self.player_tab_loaded = False

        msg = f"Updated ID3 tags on {saved_count} of {rows} track(s)."
        if renamed_count > 0:
            msg += f"\nRenamed {renamed_count} file(s)."
        self.log(msg.replace("\n", " "))
        QMessageBox.information(self, "Tags Saved", msg)

    # ==========================================
    # MUSIC PLAYER METHODS
    # ==========================================
    def toggle_mini_player(self):
        if not self.is_mini_player:
            self.normal_geometry = self.saveGeometry()
            self.tabs.hide()
            self.bottom_bar_widget.hide()

            self.np_layout.removeWidget(self.np_group)
            self.main_layout.insertWidget(0, self.np_group)
            self.np_group.show()

            self.btn_mini_player.setText("Full View")
            self.setMinimumSize(580, 350)
            self.resize(620, 380)
            self.is_mini_player = True
        else:
            self.main_layout.removeWidget(self.np_group)
            self.np_layout.insertWidget(0, self.np_group)

            self.tabs.show()
            self.bottom_bar_widget.show()
            self.btn_mini_player.setText("Mini Player")
            self.setMinimumSize(0, 0)

            if self.normal_geometry:
                self.restoreGeometry(self.normal_geometry)
            else:
                self.resize(1500, 860)

            self.is_mini_player = False

    def setup_player_shortcuts(self):
        ctx = Qt.ShortcutContext.WindowShortcut

        self.sc_mini_player = QShortcut(QKeySequence("Ctrl+M"), self)
        self.sc_mini_player.setContext(ctx)
        self.sc_mini_player.activated.connect(self.toggle_mini_player)

        self.sc_player_play_pause = QShortcut(QKeySequence(Qt.Key.Key_Space), self)
        self.sc_player_play_pause.setContext(ctx)
        self.sc_player_play_pause.activated.connect(
            lambda: self.run_player_shortcut(self.player_toggle_play_pause)
        )

        self.sc_player_next = QShortcut(QKeySequence(Qt.Key.Key_Right), self)
        self.sc_player_next.setContext(ctx)
        self.sc_player_next.activated.connect(
            lambda: self.run_player_shortcut(self.player_next_track)
        )

        self.sc_player_prev = QShortcut(QKeySequence(Qt.Key.Key_Left), self)
        self.sc_player_prev.setContext(ctx)
        self.sc_player_prev.activated.connect(
            lambda: self.run_player_shortcut(self.player_prev_track)
        )

        self.sc_player_vol_up = QShortcut(QKeySequence(Qt.Key.Key_Plus), self)
        self.sc_player_vol_up.setContext(ctx)
        self.sc_player_vol_up.activated.connect(
            lambda: self.run_player_shortcut(lambda: self.player_adjust_volume(5))
        )

        self.sc_player_vol_up_eq = QShortcut(QKeySequence(Qt.Key.Key_Equal), self)
        self.sc_player_vol_up_eq.setContext(ctx)
        self.sc_player_vol_up_eq.activated.connect(
            lambda: self.run_player_shortcut(lambda: self.player_adjust_volume(5))
        )

        self.sc_player_vol_down = QShortcut(QKeySequence(Qt.Key.Key_Minus), self)
        self.sc_player_vol_down.setContext(ctx)
        self.sc_player_vol_down.activated.connect(
            lambda: self.run_player_shortcut(lambda: self.player_adjust_volume(-5))
        )

        self.sc_player_mute = QShortcut(QKeySequence(Qt.Key.Key_M), self)
        self.sc_player_mute.setContext(ctx)
        self.sc_player_mute.activated.connect(
            lambda: self.run_player_shortcut(self.player_toggle_mute)
        )

        self.sc_player_queue_up = QShortcut(QKeySequence(Qt.Key.Key_Up), self.tab_player)
        self.sc_player_queue_up.setContext(Qt.ShortcutContext.WidgetWithChildrenShortcut)
        self.sc_player_queue_up.activated.connect(
            lambda: self.run_player_shortcut(lambda: self.player_move_selection(-1))
        )

        self.sc_player_queue_down = QShortcut(QKeySequence(Qt.Key.Key_Down), self.tab_player)
        self.sc_player_queue_down.setContext(Qt.ShortcutContext.WidgetWithChildrenShortcut)
        self.sc_player_queue_down.activated.connect(
            lambda: self.run_player_shortcut(lambda: self.player_move_selection(1))
        )

        self.sc_player_play_highlighted = QShortcut(QKeySequence(Qt.Key.Key_Return), self.tab_player)
        self.sc_player_play_highlighted.setContext(Qt.ShortcutContext.WidgetWithChildrenShortcut)
        self.sc_player_play_highlighted.activated.connect(
            lambda: self.run_player_shortcut(self.player_play_highlighted_queue_item)
        )

    def run_player_shortcut(self, action):
        if isinstance(QApplication.focusWidget(), (QLineEdit, QTextEdit)):
            return
        if not self.is_mini_player and self.tabs.currentWidget() != self.tab_player:
            return
        action()

    def player_move_selection(self, delta):
        target_list = (
            self.player_browser_list
            if self.player_browser_list.hasFocus()
            else self.player_queue_list
        )

        count = target_list.count()
        if count == 0:
            return

        current_row = target_list.currentRow()
        if current_row < 0:
            new_row = 0 if delta > 0 else count - 1
        else:
            new_row = max(0, min(count - 1, current_row + delta))

        target_list.setCurrentRow(new_row)
        target_list.scrollToItem(target_list.item(new_row))

    def player_play_highlighted_queue_item(self):
        if self.player_browser_list.hasFocus():
            self.play_selected_browser_items()
            return
        row = self.player_queue_list.currentRow()
        if row >= 0:
            self.play_player_queue_index(row)

    def player_adjust_volume(self, delta):
        new_vol = max(0, min(100, self.slider_player_vol.value() + delta))
        if self.audio_output.isMuted() and delta > 0:
            self.audio_output.setMuted(False)
            self.lbl_player_vol.setText("Volume:")
        self.slider_player_vol.setValue(new_vol)
        self.log(f"Volume: {new_vol}%")

    def player_toggle_mute(self):
        muted = not self.audio_output.isMuted()
        self.audio_output.setMuted(muted)
        self.lbl_player_vol.setText("Muted:" if muted else "Volume:")
        self.log("Audio muted." if muted else f"Audio unmuted ({self.slider_player_vol.value()}%).")

    def format_ms(self, ms):
        total_sec = max(0, int(ms // 1000))
        mins, secs = divmod(total_sec, 60)
        hours, mins = divmod(mins, 60)
        if hours > 0:
            return f"{hours:02d}:{mins:02d}:{secs:02d}"
        return f"{mins:02d}:{secs:02d}"

    def load_player_browser(self):
        self.player_browser_list.clear()
        mode = self.combo_player_source.currentIndex()
        src_dir = self.settings.get("source_dir", "").strip()

        if mode == 0:
            if not src_dir or not os.path.isdir(src_dir):
                self.log(f"Source library not found: {src_dir}")
                return
            supported_exts = (".mp3", ".flac", ".wav", ".ogg", ".m4a")
            entries = []
            for root, _, files in os.walk(src_dir):
                for fname in files:
                    if fname.lower().endswith(supported_exts):
                        full_path = os.path.join(root, fname)
                        rel_path = os.path.relpath(full_path, src_dir)
                        entries.append((rel_path, full_path))
            entries.sort(key=lambda x: x[0].lower())
            for rel_path, full_path in entries:
                item = QListWidgetItem(rel_path)
                item.setData(Qt.ItemDataRole.UserRole, full_path)
                item.setData(Qt.ItemDataRole.UserRole + 1, "track")
                self.player_browser_list.addItem(item)
            self.log(f"Player loaded {len(entries)} library tracks.")
        else:
            search_dirs = []
            pl_dir = self.settings.get("playlist_dir", "").strip()
            if pl_dir and os.path.isdir(pl_dir):
                search_dirs.append(("Local", pl_dir))
            dap_dir = self.settings.get("dap_dir", "").strip()
            if dap_dir and os.path.isdir(dap_dir):
                mount_root = self.get_mount_point(dap_dir)
                dap_root = mount_root if mount_root not in ["/", "/home"] else dap_dir
                if os.path.realpath(dap_root) != os.path.realpath(pl_dir):
                    search_dirs.append(("DAP", dap_root))

            seen = set()
            count = 0
            for label, folder in search_dirs:
                for fname in sorted(os.listdir(folder), key=str.lower):
                    full_path = os.path.join(folder, fname)
                    if os.path.isfile(full_path) and fname.lower().endswith((".m3u", ".m3u8")):
                        real_p = os.path.realpath(full_path)
                        if real_p in seen:
                            continue
                        seen.add(real_p)
                        item = QListWidgetItem(f"[{label}] {fname}")
                        item.setData(Qt.ItemDataRole.UserRole, full_path)
                        item.setData(Qt.ItemDataRole.UserRole + 1, "playlist")
                        self.player_browser_list.addItem(item)
                        count += 1
            self.log(f"Found {count} saved playlist(s).")

        self.player_tab_loaded = True
        self.filter_player_browser()

    def filter_player_browser(self, *args):
        query = self.in_player_search.text().strip().lower()
        for i in range(self.player_browser_list.count()):
            item = self.player_browser_list.item(i)
            item.setHidden(query not in item.text().lower())

    def resolve_m3u_tracks(self, m3u_path):
        src_dir = self.settings.get("source_dir", "").strip()
        prefix = self.settings.get("dap_music_prefix", "Music").strip().strip("/\\")
        prefix_lower = f"{prefix.lower()}/" if prefix else ""
        m3u_dir = os.path.dirname(os.path.abspath(m3u_path))

        resolved = []
        try:
            with open(m3u_path, "r", encoding="utf-8-sig", errors="replace") as f:
                lines = f.read().splitlines()
        except Exception:
            return resolved

        for raw in lines:
            entry = raw.strip()
            if not entry or entry.startswith("#"):
                continue
            norm = entry.replace("\\", "/")
            norm = re.sub(r'^[a-zA-Z]:/', '', norm)

            direct_candidate = os.path.normpath(os.path.join(m3u_dir, norm.lstrip("/")))
            if os.path.isfile(direct_candidate):
                resolved.append(direct_candidate)
                continue

            stripped = norm.lstrip("/")
            stripped = re.sub(r'^(\.\./)+', '', stripped)
            if prefix_lower and stripped.lower().startswith(prefix_lower):
                stripped = stripped[len(prefix_lower):]

            if src_dir:
                local_candidate = os.path.normpath(os.path.join(src_dir, stripped))
                if os.path.isfile(local_candidate):
                    resolved.append(local_candidate)

        return resolved

    def collect_tracks_from_browser_items(self, items):
        tracks = []
        for item in items:
            path = item.data(Qt.ItemDataRole.UserRole)
            kind = item.data(Qt.ItemDataRole.UserRole + 1)
            if kind == "track" and os.path.isfile(path):
                tracks.append(path)
            elif kind == "playlist" and os.path.isfile(path):
                tracks.extend(self.resolve_m3u_tracks(path))
        return tracks

    def add_paths_to_player_queue(self, paths):
        src_dir = self.settings.get("source_dir", "").strip()
        for p in paths:
            if src_dir and os.path.abspath(p).startswith(os.path.abspath(src_dir)):
                label = os.path.relpath(p, src_dir)
            else:
                label = os.path.basename(p)
            q_item = QListWidgetItem(label)
            q_item.setData(Qt.ItemDataRole.UserRole, p)
            self.player_queue_list.addItem(q_item)

    def on_player_browser_double_clicked(self, item):
        tracks = self.collect_tracks_from_browser_items([item])
        if not tracks:
            QMessageBox.warning(self, "No Tracks Found", "Could not locate playable audio files for that selection.")
            return
        start_idx = self.player_queue_list.count()
        self.add_paths_to_player_queue(tracks)
        self.play_player_queue_index(start_idx)

    def play_selected_browser_items(self):
        selected = self.player_browser_list.selectedItems()
        if not selected:
            return
        tracks = self.collect_tracks_from_browser_items(selected)
        if not tracks:
            QMessageBox.warning(self, "No Tracks Found", "Could not locate playable audio files for that selection.")
            return
        self.player_queue_list.clear()
        self.add_paths_to_player_queue(tracks)
        self.play_player_queue_index(0)

    def enqueue_selected_browser_items(self):
        selected = self.player_browser_list.selectedItems()
        if not selected:
            return
        tracks = self.collect_tracks_from_browser_items(selected)
        if not tracks:
            return
        was_empty = (self.player_queue_list.count() == 0)
        self.add_paths_to_player_queue(tracks)
        self.log(f"Added {len(tracks)} track(s) to player queue.")
        if was_empty:
            self.play_player_queue_index(0)

    def on_player_queue_double_clicked(self, item):
        row = self.player_queue_list.row(item)
        self.play_player_queue_index(row)

    def play_player_queue_index(self, index, auto_play=True, seek_ms=0):
        if index < 0 or index >= self.player_queue_list.count():
            return

        self.player_current_index = index
        self.player_queue_list.setCurrentRow(index)

        for i in range(self.player_queue_list.count()):
            it = self.player_queue_list.item(i)
            font = it.font()
            font.setBold(i == index)
            it.setFont(font)

        item = self.player_queue_list.item(index)
        file_path = item.data(Qt.ItemDataRole.UserRole)
        if not file_path or not os.path.isfile(file_path):
            self.log(f"Missing audio file: {file_path}")
            return

        title = os.path.splitext(os.path.basename(file_path))[0]
        artist = ""
        album = ""
        cover_pix = QPixmap()

        if file_path.lower().endswith(".mp3"):
            try:
                audio = MP3(file_path, ID3=ID3)
                if audio.tags:
                    if "TIT2" in audio.tags and audio.tags["TIT2"].text:
                        title = str(audio.tags["TIT2"].text[0])
                    if "TPE1" in audio.tags and audio.tags["TPE1"].text:
                        artist = str(audio.tags["TPE1"].text[0])
                    if "TALB" in audio.tags and audio.tags["TALB"].text:
                        album = str(audio.tags["TALB"].text[0])
                    apics = audio.tags.getall("APIC")
                    if apics:
                        img = QImage()
                        if img.loadFromData(apics[0].data):
                            cover_pix = QPixmap.fromImage(img).scaled(
                                200, 200, Qt.AspectRatioMode.KeepAspectRatio, Qt.TransformationMode.SmoothTransformation
                            )
            except Exception:
                pass

        artist_display = artist or "-"
        album_display = album or os.path.basename(os.path.dirname(file_path))

        self.lbl_player_title.setText(f"<b>Song:</b> {title}")
        self.lbl_player_artist.setText(f"<b>Artist:</b> {artist_display}")
        self.lbl_player_album.setText(f"<b>Album:</b> {album_display}")
        self.lbl_player_file_info.setText(f"<b>File:</b> {os.path.basename(file_path)}")

        if not cover_pix.isNull():
            self.lbl_player_art.setPixmap(cover_pix)
        else:
            self.lbl_player_art.setPixmap(QPixmap())
            self.lbl_player_art.setText("No Cover")

        self.pending_seek_ms = max(0, int(seek_ms))
        self.media_player.setSource(QUrl.fromLocalFile(file_path))
        if auto_play:
            self.media_player.play()
            self.log(f"Playing: {artist} - {album} - {title}")
        else:
            self.lbl_player_elapsed.setText(self.format_ms(self.pending_seek_ms))
            self.log(f"Restored: {artist} - {album} - {title} ({self.format_ms(self.pending_seek_ms)})")

    def player_toggle_play_pause(self):
        state = self.media_player.playbackState()
        if state == QMediaPlayer.PlaybackState.PlayingState:
            self.media_player.pause()
        elif state == QMediaPlayer.PlaybackState.PausedState:
            self.media_player.play()
        else:
            if self.player_queue_list.count() > 0:
                idx = self.player_current_index if self.player_current_index >= 0 else self.player_queue_list.currentRow()
                target_idx = idx if idx >= 0 else 0
                if self.media_player.source().isEmpty():
                    self.play_player_queue_index(target_idx, auto_play=True)
                else:
                    self.media_player.play()

    def player_stop(self):
        self.pending_seek_ms = 0
        self.media_player.stop()

    def player_prev_track(self):
        if self.player_queue_list.count() == 0:
            return
        if self.media_player.position() > 3000:
            self.media_player.setPosition(0)
            return
        prev_idx = self.player_current_index - 1
        if prev_idx < 0:
            prev_idx = self.player_queue_list.count() - 1 if self.chk_player_repeat.isChecked() else 0
        self.play_player_queue_index(prev_idx)

    def player_next_track(self):
        count = self.player_queue_list.count()
        if count == 0:
            return
        next_idx = self.player_current_index + 1
        if next_idx >= count:
            if self.chk_player_repeat.isChecked():
                next_idx = 0
            else:
                self.media_player.stop()
                return
        self.play_player_queue_index(next_idx)

    def player_shuffle_queue(self):
        count = self.player_queue_list.count()
        if count < 2:
            return
        current_path = None
        if 0 <= self.player_current_index < count:
            current_path = self.player_queue_list.item(self.player_current_index).data(Qt.ItemDataRole.UserRole)

        entries = [
            (self.player_queue_list.item(i).text(), self.player_queue_list.item(i).data(Qt.ItemDataRole.UserRole))
            for i in range(count)
        ]
        random.shuffle(entries)
        self.player_queue_list.clear()
        new_active = -1
        for idx, (label, path) in enumerate(entries):
            it = QListWidgetItem(label)
            it.setData(Qt.ItemDataRole.UserRole, path)
            if path == current_path:
                new_active = idx
                f = it.font()
                f.setBold(True)
                it.setFont(f)
            self.player_queue_list.addItem(it)
        self.player_current_index = new_active
        if new_active >= 0:
            self.player_queue_list.setCurrentRow(new_active)

    def player_remove_selected(self):
        row = self.player_queue_list.currentRow()
        if row < 0:
            return
        self.player_queue_list.takeItem(row)
        if row == self.player_current_index:
            self.pending_seek_ms = 0
            self.media_player.stop()
            self.player_current_index = -1
        elif row < self.player_current_index:
            self.player_current_index -= 1

    def player_clear_queue(self):
        self.pending_seek_ms = 0
        self.media_player.stop()
        self.player_queue_list.clear()
        self.player_current_index = -1
        self.lbl_player_title.setText("<b>Song:</b> Nothing Playing")
        self.lbl_player_artist.setText("<b>Artist:</b> -")
        self.lbl_player_album.setText("<b>Album:</b> -")
        self.lbl_player_file_info.setText("<b>File:</b> -")
        self.lbl_player_art.setPixmap(QPixmap())
        self.lbl_player_art.setText("No Cover")
        self.lbl_player_elapsed.setText("00:00")
        self.lbl_player_duration.setText("00:00")
        self.slider_player_seek.setRange(0, 0)

    def on_player_position_changed(self, pos):
        if not self.player_is_seeking and self.pending_seek_ms == 0:
            self.slider_player_seek.setValue(pos)
            self.lbl_player_elapsed.setText(self.format_ms(pos))

    def on_player_duration_changed(self, dur):
        self.slider_player_seek.setRange(0, dur)
        self.lbl_player_duration.setText(self.format_ms(dur))
        if self.pending_seek_ms > 0 and dur > 0:
            target = min(self.pending_seek_ms, dur)
            self.slider_player_seek.setValue(target)
            self.lbl_player_elapsed.setText(self.format_ms(target))

    def on_seek_pressed(self):
        self.player_is_seeking = True

    def on_seek_moved(self, pos):
        self.lbl_player_elapsed.setText(self.format_ms(pos))

    def on_seek_released(self):
        self.player_is_seeking = False
        self.pending_seek_ms = 0
        self.media_player.setPosition(self.slider_player_seek.value())

    def on_volume_changed(self, val):
        self.audio_output.setVolume(val / 100.0)

    def on_player_state_changed(self, state):
        if state == QMediaPlayer.PlaybackState.PlayingState:
            self.btn_player_play_pause.setText("Pause")
        else:
            self.btn_player_play_pause.setText("Play")

    def on_player_media_status_changed(self, status):
        if status in (QMediaPlayer.MediaStatus.LoadedMedia, QMediaPlayer.MediaStatus.BufferedMedia):
            if self.pending_seek_ms > 0:
                seek_target = self.pending_seek_ms
                self.pending_seek_ms = 0
                self.media_player.setPosition(seek_target)
                self.slider_player_seek.setValue(seek_target)
                self.lbl_player_elapsed.setText(self.format_ms(seek_target))
        elif status == QMediaPlayer.MediaStatus.EndOfMedia:
            self.player_next_track()

    # ==========================================
    # ALBUM ART MANAGER & EDITOR METHODS
    # ==========================================
    def get_album_art_status(self, folder_path):
        mp3s = sorted([
            os.path.join(folder_path, f) for f in os.listdir(folder_path)
            if f.lower().endswith(".mp3")
        ])
        if not mp3s:
            return "empty", 0

        with_art = 0
        for mp3_path in mp3s:
            try:
                audio = MP3(mp3_path, ID3=ID3)
                if audio.tags and audio.tags.getall("APIC"):
                    with_art += 1
            except Exception:
                pass

        if with_art == 0:
            return "missing", len(mp3s)
        elif with_art < len(mp3s):
            return "partial", len(mp3s)
        return "ok", len(mp3s)

    def load_art_albums(self):
        src_dir = self.settings.get("source_dir", "").strip()
        self.art_album_list.blockSignals(True)
        self.art_album_list.clear()

        if not src_dir or not os.path.isdir(src_dir):
            self.art_album_list.blockSignals(False)
            self.log(f"Source library not found: {src_dir}")
            return

        album_entries = []
        for root, _, files in os.walk(src_dir):
            mp3_files = [f for f in files if f.lower().endswith(".mp3")]
            if mp3_files:
                rel_dir = os.path.relpath(root, src_dir)
                status, count = self.get_album_art_status(root)
                album_entries.append((rel_dir, root, status, count))

        album_entries.sort(key=lambda x: x[0].lower())

        for rel_dir, full_dir, status, count in album_entries:
            prefix = ""
            if status == "missing":
                prefix = "[No Art] "
            elif status == "partial":
                prefix = "[Partial Art] "
            item = QListWidgetItem(f"{prefix}{rel_dir} ({count})")
            item.setData(Qt.ItemDataRole.UserRole, full_dir)
            item.setData(Qt.ItemDataRole.UserRole + 1, rel_dir)
            item.setData(Qt.ItemDataRole.UserRole + 2, status)
            self.art_album_list.addItem(item)

        self.art_album_list.blockSignals(False)
        self.art_tab_loaded = True
        self.filter_art_albums()
        self.log(f"Loaded {len(album_entries)} album folders.")

    def filter_art_albums(self, *args):
        query = self.in_art_filter.text().strip().lower()
        missing_only = self.chk_art_missing_only.isChecked()
        for i in range(self.art_album_list.count()):
            item = self.art_album_list.item(i)
            rel_dir = (item.data(Qt.ItemDataRole.UserRole + 1) or "").lower()
            status = item.data(Qt.ItemDataRole.UserRole + 2)
            matches_search = query in rel_dir
            matches_missing = (not missing_only) or (status in ("missing", "partial"))
            item.setHidden(not (matches_search and matches_missing))

    def clear_art_tab_results(self):
        for i in reversed(range(self.art_tab_results_layout.count())):
            w = self.art_tab_results_layout.itemAt(i).widget()
            if w:
                w.setParent(None)
        self.art_tab_search_buttons.clear()

    def extract_first_embedded_image(self, folder_path):
        if not folder_path or not os.path.isdir(folder_path):
            return QImage()
        mp3s = sorted([
            os.path.join(folder_path, f) for f in os.listdir(folder_path)
            if f.lower().endswith(".mp3")
        ])
        for mp3_path in mp3s:
            try:
                audio = MP3(mp3_path, ID3=ID3)
                if audio.tags:
                    apics = audio.tags.getall("APIC")
                    if apics:
                        img = QImage()
                        if img.loadFromData(apics[0].data):
                            return img
            except Exception:
                pass
        return QImage()

    def on_art_album_selected(self, current, previous):
        if not current:
            return
        folder_path = current.data(Qt.ItemDataRole.UserRole)
        rel_dir = current.data(Qt.ItemDataRole.UserRole + 1) or ""
        self.clear_art_tab_results()

        curr_img = self.extract_first_embedded_image(folder_path)
        if not curr_img.isNull():
            pix = QPixmap.fromImage(curr_img).scaled(
                166, 166, Qt.AspectRatioMode.KeepAspectRatio, Qt.TransformationMode.SmoothTransformation
            )
            self.lbl_curr_art.setPixmap(pix)
            self.lbl_curr_art_info.setText(f"{curr_img.width()}x{curr_img.height()} px")
        else:
            self.lbl_curr_art.setPixmap(QPixmap())
            self.lbl_curr_art.setText("No Embedded Art")
            self.lbl_curr_art_info.setText("-")

        parts = rel_dir.replace("\\", "/").split("/")
        guess_artist = parts[0] if len(parts) >= 2 else ""
        guess_album = parts[-1] if parts else ""

        mp3s = sorted([
            os.path.join(folder_path, f) for f in os.listdir(folder_path)
            if f.lower().endswith(".mp3")
        ])
        if mp3s:
            try:
                audio = MP3(mp3s[0], ID3=ID3)
                if audio.tags:
                    if "TPE1" in audio.tags and audio.tags["TPE1"].text:
                        guess_artist = str(audio.tags["TPE1"].text[0])
                    if "TALB" in audio.tags and audio.tags["TALB"].text:
                        guess_album = str(audio.tags["TALB"].text[0])
            except Exception:
                pass

        self.in_art_search_artist.setText(guess_artist)
        self.in_art_search_album.setText(guess_album)

    def copy_current_to_editor(self):
        item = self.art_album_list.currentItem()
        if not item:
            QMessageBox.information(self, "No Album Selected", "Select an album folder on the left first.")
            return
        folder_path = item.data(Qt.ItemDataRole.UserRole)
        curr_img = self.extract_first_embedded_image(folder_path)
        if curr_img.isNull():
            QMessageBox.information(self, "No Embedded Art", "This album has no embedded artwork to edit.")
            return
        self.art_tab_raw_image = curr_img
        self.art_tab_rotation = 0
        self.update_art_tab_preview()

    def load_local_art_file(self):
        start_dir = self.settings.get("source_dir", os.path.expanduser("~"))
        img_path, _ = QFileDialog.getOpenFileName(
            self,
            "Select Album Cover Image",
            start_dir,
            "Images (*.jpg *.jpeg *.png *.webp *.bmp);;All Files (*)"
        )
        if not img_path:
            return
        img = QImage(img_path)
        if img.isNull():
            QMessageBox.warning(self, "Invalid Image", "Could not load the selected image file.")
            return
        self.art_tab_raw_image = img
        self.art_tab_rotation = 0
        self.update_art_tab_preview()
        self.log(f"Loaded local cover image: {os.path.basename(img_path)}")

    def add_art_tab_candidate(self, pix, full_url, tooltip):
        if pix is None or pix.isNull() or pix.width() == 0:
            return
        btn = QPushButton()
        btn.setIcon(QIcon(pix))
        btn.setIconSize(QSize(92, 92))
        btn.setFixedSize(100, 100)
        btn.setCursor(Qt.CursorShape.PointingHandCursor)
        btn.setToolTip(tooltip)
        btn.clicked.connect(lambda checked, u=full_url, b=btn: self.fetch_full_art_candidate(u, b))
        self.art_tab_results_layout.addWidget(btn)
        self.art_tab_search_buttons.append(btn)

    def search_album_art_online(self):
        artist = self.in_art_search_artist.text().strip()
        album = self.in_art_search_album.text().strip()
        if not artist and not album:
            QMessageBox.warning(self, "Missing Search Info", "Enter an Artist or Album name to search.")
            return

        self.btn_art_search.setEnabled(False)
        self.btn_art_search.setText("Searching...")
        self.clear_art_tab_results()
        self.log(f"Searching artwork for {artist} - {album}...")
        QApplication.processEvents()

        query = urllib.parse.quote(f"{artist} {album}".strip())
        headers = {'User-Agent': 'Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 Chrome/130.0.0.0 Safari/537.36'}

        # 1. Deezer Search
        deezer_url = f"https://api.deezer.com/search/album?q={query}&limit=5"
        try:
            req = urllib.request.Request(deezer_url, headers=headers)
            with urllib.request.urlopen(req, timeout=8) as response:
                data = json.loads(response.read().decode())
                for entry in data.get("data", []):
                    thumb_url = entry.get("cover_medium")
                    xl_url = entry.get("cover_xl") or entry.get("cover_big")
                    if thumb_url and xl_url:
                        pix, _ = self.fetch_pixmap_from_url(thumb_url, headers, timeout=6)
                        if pix:
                            self.add_art_tab_candidate(pix, xl_url, f"Deezer: {entry.get('title', 'Cover')}")
        except Exception:
            pass

        # 2. iTunes Search API Fallback / Supplement
        if len(self.art_tab_search_buttons) < 3:
            itunes_url = f"https://itunes.apple.com/search?term={query}&entity=album&limit=5"
            try:
                req = urllib.request.Request(itunes_url, headers=headers)
                with urllib.request.urlopen(req, timeout=8) as response:
                    data = json.loads(response.read().decode())
                    for entry in data.get("results", []):
                        art_100 = entry.get("artworkUrl100")
                        if art_100:
                            xl_url = art_100.replace("100x100bb", "600x600bb")
                            pix, _ = self.fetch_pixmap_from_url(art_100, headers, timeout=6)
                            if pix:
                                self.add_art_tab_candidate(pix, xl_url, f"iTunes: {entry.get('collectionName', 'Cover')}")
            except Exception:
                pass

        found = len(self.art_tab_search_buttons)
        self.btn_art_search.setText("Search Online Art")
        self.btn_art_search.setEnabled(True)
        self.log(f"Found {found} artwork option(s)." if found else "No online artwork found.")

    def fetch_full_art_candidate(self, image_url, clicked_btn):
        for b in self.art_tab_search_buttons:
            b.setStyleSheet("")
        clicked_btn.setStyleSheet("border: 3px solid #0078D7; background-color: #cce8ff;")

        self.log("Downloading full-resolution cover...")
        QApplication.processEvents()
        try:
            headers = {'User-Agent': 'Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 Chrome/130.0.0.0 Safari/537.36'}
            req = urllib.request.Request(image_url, headers=headers)
            raw_data = urllib.request.urlopen(req, timeout=10).read()
            img = QImage()
            if img.loadFromData(raw_data) and not img.isNull():
                self.art_tab_raw_image = img
                self.art_tab_rotation = 0
                self.update_art_tab_preview()
                self.log("Cover loaded into editor.")
            else:
                QMessageBox.warning(self, "Image Error", "Failed to decode downloaded artwork.")
        except Exception as e:
            QMessageBox.warning(self, "Download Error", f"Failed to download cover:\n{e}")

    def rotate_art_tab_image(self):
        if self.art_tab_raw_image.isNull():
            return
        self.art_tab_rotation = (self.art_tab_rotation + 90) % 360
        self.update_art_tab_preview()

    def build_processed_art_image(self):
        if self.art_tab_raw_image.isNull():
            return QImage()

        img = self.art_tab_raw_image.copy()

        # 1. Rotation
        if self.art_tab_rotation != 0:
            transform = QTransform().rotate(self.art_tab_rotation)
            img = img.transformed(transform, Qt.TransformationMode.SmoothTransformation)

        # 2. Square Center Crop
        if self.chk_art_square.isChecked() and img.width() != img.height():
            side = min(img.width(), img.height())
            ox = (img.width() - side) // 2
            oy = (img.height() - side) // 2
            img = img.copy(ox, oy, side, side)

        # 3. Resize
        size_idx = self.combo_art_size.currentIndex()
        target_dim = {0: 500, 1: 800, 2: 1000}.get(size_idx, 0)
        if target_dim > 0:
            if self.chk_art_square.isChecked():
                img = img.scaled(
                    target_dim, target_dim,
                    Qt.AspectRatioMode.IgnoreAspectRatio,
                    Qt.TransformationMode.SmoothTransformation
                )
            else:
                img = img.scaled(
                    target_dim, target_dim,
                    Qt.AspectRatioMode.KeepAspectRatio,
                    Qt.TransformationMode.SmoothTransformation
                )

        # 4. Grayscale
        if self.chk_art_grayscale.isChecked():
            img = img.convertToFormat(QImage.Format.Format_Grayscale8).convertToFormat(QImage.Format.Format_RGB32)

        return img

    def update_art_tab_preview(self, *args):
        processed = self.build_processed_art_image()
        if processed.isNull():
            self.lbl_new_art.setPixmap(QPixmap())
            self.lbl_new_art.setText("No image loaded")
            self.lbl_new_art_info.setText("-")
            return

        pix = QPixmap.fromImage(processed).scaled(
            166, 166, Qt.AspectRatioMode.KeepAspectRatio, Qt.TransformationMode.SmoothTransformation
        )
        self.lbl_new_art.setPixmap(pix)
        self.lbl_new_art_info.setText(f"{processed.width()}x{processed.height()} px")

    def embed_art_to_selected_album(self):
        item = self.art_album_list.currentItem()
        if not item:
            QMessageBox.warning(self, "No Album Selected", "Select an album folder on the left first.")
            return

        processed = self.build_processed_art_image()
        if processed.isNull():
            QMessageBox.warning(self, "No Image Ready", "Search online, load a local image, or click 'Edit Current Art' first.")
            return

        folder_path = item.data(Qt.ItemDataRole.UserRole)
        rel_dir = item.data(Qt.ItemDataRole.UserRole + 1)
        mp3_files = sorted([
            os.path.join(folder_path, f) for f in os.listdir(folder_path)
            if f.lower().endswith(".mp3")
        ])

        if not mp3_files:
            QMessageBox.warning(self, "No MP3 Files", "No MP3 files found in the selected folder.")
            return

        buf = QBuffer()
        buf.open(QIODevice.OpenModeFlag.WriteOnly)
        if not processed.save(buf, "JPEG", 95):
            QMessageBox.critical(self, "Encoding Error", "Failed to encode cover image as JPEG.")
            return
        jpeg_bytes = bytes(buf.data())
        buf.close()

        updated = 0
        for mp3_path in mp3_files:
            try:
                audio = MP3(mp3_path, ID3=ID3)
                if audio.tags is None:
                    audio.add_tags()
                audio.tags.delall("APIC")
                audio.tags.add(
                    APIC(
                        encoding=3,
                        mime="image/jpeg",
                        type=3,
                        desc="Front Cover",
                        data=jpeg_bytes
                    )
                )
                audio.save(v2_version=3)
                updated += 1
            except Exception as e:
                self.log(f"Error embedding art in {os.path.basename(mp3_path)}: {e}")

        item.setText(f"{rel_dir} ({len(mp3_files)})")
        item.setData(Qt.ItemDataRole.UserRole + 2, "ok")
        self.on_art_album_selected(item, None)
        self.filter_art_albums()

        self.log(f"Embedded {processed.width()}x{processed.height()} cover into {updated} track(s) in {rel_dir}.")
        QMessageBox.information(
            self, "Cover Embedded",
            f"Embedded {processed.width()}x{processed.height()} cover art into {updated} of {len(mp3_files)} track(s)."
        )

    def remove_art_from_selected_album(self):
        item = self.art_album_list.currentItem()
        if not item:
            QMessageBox.warning(self, "No Album Selected", "Select an album folder on the left first.")
            return

        folder_path = item.data(Qt.ItemDataRole.UserRole)
        rel_dir = item.data(Qt.ItemDataRole.UserRole + 1)
        mp3_files = sorted([
            os.path.join(folder_path, f) for f in os.listdir(folder_path)
            if f.lower().endswith(".mp3")
        ])

        reply = QMessageBox.question(
            self, "Remove Embedded Art",
            f"Strip embedded album art from all {len(mp3_files)} track(s) in:\n{rel_dir}?",
            QMessageBox.StandardButton.Yes | QMessageBox.StandardButton.No
        )
        if reply == QMessageBox.StandardButton.No:
            return

        cleared = 0
        for mp3_path in mp3_files:
            try:
                audio = MP3(mp3_path, ID3=ID3)
                if audio.tags and audio.tags.getall("APIC"):
                    audio.tags.delall("APIC")
                    audio.save(v2_version=3)
                    cleared += 1
            except Exception:
                pass

        item.setText(f"[No Art] {rel_dir} ({len(mp3_files)})")
        item.setData(Qt.ItemDataRole.UserRole + 2, "missing")
        self.on_art_album_selected(item, None)
        self.filter_art_albums()
        self.log(f"Removed embedded cover art from {cleared} track(s) in {rel_dir}.")

    # ==========================================
    # PLAYLIST MANAGER METHODS
    # ==========================================
    def load_playlist_songs(self):
        src_dir = self.settings.get("source_dir", "")
        self.pl_song_list.blockSignals(True)
        self.pl_song_list.clear()
        self.library_item_map.clear()

        if not src_dir or not os.path.isdir(src_dir):
            self.pl_song_list.blockSignals(False)
            self.log(f"Source library not found: {src_dir}")
            return

        existing_queued = {self.pl_queue_list.item(i).text() for i in range(self.pl_queue_list.count())}

        supported_exts = (".mp3", ".flac", ".wav", ".ogg", ".m4a", ".ape", ".dsf", ".dff")
        rel_paths = []

        for root, _, files in os.walk(src_dir):
            for fname in files:
                if fname.lower().endswith(supported_exts):
                    full_path = os.path.join(root, fname)
                    rel_path = os.path.relpath(full_path, src_dir)
                    rel_paths.append(rel_path)

        rel_paths.sort(key=lambda s: s.lower())

        for rel_path in rel_paths:
            item = QListWidgetItem(rel_path)
            item.setFlags(item.flags() | Qt.ItemFlag.ItemIsUserCheckable)
            item.setCheckState(Qt.CheckState.Checked if rel_path in existing_queued else Qt.CheckState.Unchecked)
            self.pl_song_list.addItem(item)
            self.library_item_map[rel_path] = item

        self.pl_song_list.blockSignals(False)
        self.playlist_tracks_loaded = True
        self.update_selected_count()
        self.filter_playlist_songs()
        self.log(f"Loaded {len(rel_paths)} tracks from library.")

    def add_track_to_queue(self, track_path):
        for i in range(self.pl_queue_list.count()):
            if self.pl_queue_list.item(i).text() == track_path:
                return
        self.pl_queue_list.addItem(track_path)

    def remove_track_from_queue(self, track_path):
        for i in reversed(range(self.pl_queue_list.count())):
            if self.pl_queue_list.item(i).text() == track_path:
                self.pl_queue_list.takeItem(i)

    def on_playlist_item_changed(self, item):
        track_path = item.text()
        if item.checkState() == Qt.CheckState.Checked:
            self.add_track_to_queue(track_path)
        else:
            self.remove_track_from_queue(track_path)
            if self.chk_pl_checked_only.isChecked():
                item.setHidden(True)
        self.update_selected_count()

    def move_queue_item_up(self):
        row = self.pl_queue_list.currentRow()
        if row > 0:
            item = self.pl_queue_list.takeItem(row)
            self.pl_queue_list.insertItem(row - 1, item)
            self.pl_queue_list.setCurrentRow(row - 1)

    def move_queue_item_down(self):
        row = self.pl_queue_list.currentRow()
        if 0 <= row < self.pl_queue_list.count() - 1:
            item = self.pl_queue_list.takeItem(row)
            self.pl_queue_list.insertItem(row + 1, item)
            self.pl_queue_list.setCurrentRow(row + 1)

    def shuffle_queue(self):
        count = self.pl_queue_list.count()
        if count < 2:
            return
        tracks = [self.pl_queue_list.item(i).text() for i in range(count)]
        original = list(tracks)
        random.shuffle(tracks)
        if tracks == original:
            tracks = tracks[1:] + tracks[:1]
        self.pl_queue_list.clear()
        for track in tracks:
            self.pl_queue_list.addItem(track)
        self.log(f"Shuffled {count} queued tracks.")

    def remove_queue_item(self):
        row = self.pl_queue_list.currentRow()
        if row < 0:
            return
        item = self.pl_queue_list.takeItem(row)
        track_path = item.text()

        lib_item = self.library_item_map.get(track_path)
        if lib_item:
            self.pl_song_list.blockSignals(True)
            lib_item.setCheckState(Qt.CheckState.Unchecked)
            if self.chk_pl_checked_only.isChecked():
                lib_item.setHidden(True)
            self.pl_song_list.blockSignals(False)

        self.update_selected_count()

    def clear_playlist_creator(self):
        self.in_pl_name.clear()
        self.pl_queue_list.clear()
        self.pl_song_list.blockSignals(True)
        for i in range(self.pl_song_list.count()):
            self.pl_song_list.item(i).setCheckState(Qt.CheckState.Unchecked)
        self.pl_song_list.blockSignals(False)
        self.update_selected_count()
        self.filter_playlist_songs()
        self.log("Playlist Manager queue and name cleared.")

    def filter_playlist_songs(self, *args):
        query = self.in_pl_search.text().strip().lower()
        checked_only = self.chk_pl_checked_only.isChecked()
        for i in range(self.pl_song_list.count()):
            item = self.pl_song_list.item(i)
            matches_search = (query in item.text().lower())
            matches_checked = (not checked_only) or (item.checkState() == Qt.CheckState.Checked)
            item.setHidden(not (matches_search and matches_checked))

    def toggle_visible_songs(self, check_state):
        self.pl_song_list.blockSignals(True)
        state = Qt.CheckState.Checked if check_state else Qt.CheckState.Unchecked
        for i in range(self.pl_song_list.count()):
            item = self.pl_song_list.item(i)
            if not item.isHidden():
                item.setCheckState(state)
                if check_state:
                    self.add_track_to_queue(item.text())
                else:
                    self.remove_track_from_queue(item.text())
        self.pl_song_list.blockSignals(False)
        self.update_selected_count()
        self.filter_playlist_songs()

    def update_selected_count(self):
        count = self.pl_queue_list.count()
        self.lbl_pl_count.setText(f"{count} song{'s' if count != 1 else ''}")

    def load_existing_playlist(self):
        if not self.playlist_tracks_loaded:
            self.load_playlist_songs()

        dap_dir = self.settings.get("dap_dir", "").strip()
        pl_dir = self.settings.get("playlist_dir", "").strip()
        src_dir = self.settings.get("source_dir", "").strip()

        if dap_dir and os.path.isdir(dap_dir):
            mount_root = self.get_mount_point(dap_dir)
            start_dir = mount_root if mount_root not in ["/", "/home"] else dap_dir
        elif pl_dir and os.path.isdir(pl_dir):
            start_dir = pl_dir
        elif src_dir and os.path.isdir(src_dir):
            start_dir = src_dir
        else:
            start_dir = os.path.expanduser("~")

        m3u_path, _ = QFileDialog.getOpenFileName(
            self,
            "Open Existing M3U Playlist",
            start_dir,
            "M3U Playlists (*.m3u *.m3u8);;All Files (*)"
        )
        if not m3u_path:
            return

        try:
            with open(m3u_path, "r", encoding="utf-8-sig", errors="replace") as f:
                raw_lines = f.read().splitlines()
        except Exception as e:
            QMessageBox.critical(self, "Read Error", f"Could not read playlist file:\n{e}")
            return

        prefix = self.in_pl_dap_prefix.text().strip().strip("/\\")
        prefix_lower = f"{prefix.lower()}/" if prefix else ""

        ordered_entries = []
        seen_entries = set()
        for line in raw_lines:
            entry = line.strip()
            if not entry or entry.startswith("#"):
                continue
            entry = entry.replace("\\", "/")
            entry = re.sub(r'^[a-zA-Z]:/', '', entry)
            entry = re.sub(r'^(\.\./)+', '', entry)
            entry = entry.lstrip("/")
            if prefix_lower and entry.lower().startswith(prefix_lower):
                entry = entry[len(prefix_lower):]
            key = entry.lower()
            if key not in seen_entries:
                seen_entries.add(key)
                ordered_entries.append(key)

        norm_to_item = {}
        for i in range(self.pl_song_list.count()):
            item = self.pl_song_list.item(i)
            norm_to_item[item.text().replace("\\", "/").lower()] = item

        self.pl_song_list.blockSignals(True)
        for i in range(self.pl_song_list.count()):
            self.pl_song_list.item(i).setCheckState(Qt.CheckState.Unchecked)

        self.pl_queue_list.clear()
        matched_count = 0
        for key in ordered_entries:
            lib_item = norm_to_item.get(key)
            if lib_item:
                lib_item.setCheckState(Qt.CheckState.Checked)
                self.pl_queue_list.addItem(lib_item.text())
                matched_count += 1
        self.pl_song_list.blockSignals(False)

        base_name = os.path.splitext(os.path.basename(m3u_path))[0]
        self.in_pl_name.setText(base_name)

        real_m3u_dir = os.path.dirname(os.path.realpath(m3u_path))
        if dap_dir and os.path.isdir(dap_dir):
            dap_mount = self.get_mount_point(dap_dir)
            if real_m3u_dir.startswith(os.path.realpath(dap_mount)) and dap_mount not in ["/", "/home"]:
                self.combo_pl_dest.setCurrentIndex(1)
            elif pl_dir and os.path.isdir(pl_dir) and real_m3u_dir.startswith(os.path.realpath(pl_dir)):
                self.combo_pl_dest.setCurrentIndex(0)

        self.in_pl_search.clear()
        self.update_selected_count()
        self.filter_playlist_songs()
        self.log(f"Loaded '{os.path.basename(m3u_path)}' ({matched_count} of {len(ordered_entries)} tracks matched).")

        if matched_count < len(ordered_entries):
            missing = len(ordered_entries) - matched_count
            QMessageBox.information(
                self, "Playlist Loaded",
                f"Matched {matched_count} tracks from '{os.path.basename(m3u_path)}'.\n"
                f"({missing} track(s) in the playlist were not found in your current Source Library.)"
            )

    def import_player_queue_to_playlist(self):
        if self.player_queue_list.count() == 0:
            QMessageBox.information(self, "Queue Empty", "The Music Player queue is currently empty.")
            return

        if not self.playlist_tracks_loaded:
            self.load_playlist_songs()

        src_dir = self.settings.get("source_dir", "").strip()
        abs_src = os.path.abspath(src_dir) if src_dir else ""

        norm_to_item = {}
        for i in range(self.pl_song_list.count()):
            item = self.pl_song_list.item(i)
            norm_to_item[item.text().replace("\\", "/").lower()] = item

        self.pl_song_list.blockSignals(True)
        for i in range(self.pl_song_list.count()):
            self.pl_song_list.item(i).setCheckState(Qt.CheckState.Unchecked)

        self.pl_queue_list.clear()
        added_keys = set()
        matched_count = 0
        skipped_count = 0

        for i in range(self.player_queue_list.count()):
            q_item = self.player_queue_list.item(i)
            full_path = q_item.data(Qt.ItemDataRole.UserRole) or ""

            rel_candidate = q_item.text()
            if abs_src and full_path and os.path.abspath(full_path).startswith(abs_src):
                rel_candidate = os.path.relpath(full_path, src_dir)

            key = rel_candidate.replace("\\", "/").lower()
            lib_item = norm_to_item.get(key)
            if lib_item:
                if key not in added_keys:
                    lib_item.setCheckState(Qt.CheckState.Checked)
                    self.pl_queue_list.addItem(lib_item.text())
                    added_keys.add(key)
                    matched_count += 1
            else:
                skipped_count += 1

        self.pl_song_list.blockSignals(False)
        self.in_pl_search.clear()
        self.update_selected_count()
        self.filter_playlist_songs()
        self.log(f"Imported {matched_count} track(s) from Music Player queue into Playlist Manager.")

        if skipped_count > 0:
            QMessageBox.information(
                self,
                "Queue Imported",
                f"Imported {matched_count} track(s) from the Music Player queue.\n"
                f"({skipped_count} track(s) were skipped because they are not in your current Source Library.)"
            )

    def delete_existing_playlist(self):
        dap_dir = self.settings.get("dap_dir", "").strip()
        pl_dir = self.settings.get("playlist_dir", "").strip()
        src_dir = self.settings.get("source_dir", "").strip()

        prefer_dap = (self.combo_pl_dest.currentIndex() == 1)
        if prefer_dap and dap_dir and os.path.isdir(dap_dir):
            mount_root = self.get_mount_point(dap_dir)
            start_dir = mount_root if mount_root not in ["/", "/home"] else dap_dir
        elif pl_dir and os.path.isdir(pl_dir):
            start_dir = pl_dir
        elif dap_dir and os.path.isdir(dap_dir):
            mount_root = self.get_mount_point(dap_dir)
            start_dir = mount_root if mount_root not in ["/", "/home"] else dap_dir
        elif src_dir and os.path.isdir(src_dir):
            start_dir = src_dir
        else:
            start_dir = os.path.expanduser("~")

        m3u_path, _ = QFileDialog.getOpenFileName(
            self,
            "Select M3U Playlist to Delete",
            start_dir,
            "M3U Playlists (*.m3u *.m3u8);;All Files (*)"
        )
        if not m3u_path:
            return

        fname = os.path.basename(m3u_path)
        reply = QMessageBox.question(
            self,
            "Delete Playlist?",
            f"Permanently delete '{fname}' from:\n{os.path.dirname(m3u_path)}?",
            QMessageBox.StandardButton.Yes | QMessageBox.StandardButton.No
        )
        if reply == QMessageBox.StandardButton.No:
            return

        try:
            os.remove(m3u_path)
        except Exception as e:
            QMessageBox.critical(self, "Delete Error", f"Failed to delete playlist:\n{e}")
            return

        if self.in_pl_name.text().strip().lower() == os.path.splitext(fname)[0].lower():
            self.clear_playlist_creator()

        self.player_tab_loaded = False
        self.log(f"Deleted playlist: {m3u_path}")
        QMessageBox.information(self, "Playlist Deleted", f"Deleted '{fname}'.")

    def generate_m3u_playlist(self):
        raw_name = self.in_pl_name.text().strip()
        if not raw_name:
            QMessageBox.warning(self, "Missing Name", "Enter a playlist name first.")
            return

        selected_tracks = [self.pl_queue_list.item(i).text() for i in range(self.pl_queue_list.count())]

        if not selected_tracks:
            QMessageBox.warning(self, "No Songs Selected", "Add at least one song to the Playlist Order queue.")
            return

        safe_name = re.sub(r'[\\/*?:"<>|]', "", raw_name).strip()
        if not safe_name.lower().endswith(".m3u"):
            safe_name += ".m3u"

        save_to_dap = (self.combo_pl_dest.currentIndex() == 1)
        if save_to_dap:
            base_dir = self.settings.get("dap_dir", "").strip()
            if not base_dir or not os.path.isdir(base_dir):
                QMessageBox.warning(self, "DAP Not Mounted", f"DAP directory not found:\n{base_dir}")
                return
            mount_root = self.get_mount_point(base_dir)
            target_dir = mount_root if mount_root not in ["/", "/home"] else base_dir
        else:
            target_dir = self.settings.get("playlist_dir", "").strip()
            if not target_dir:
                QMessageBox.warning(self, "Missing Directory", "Configure a Local Playlist Dest directory in Settings first.")
                return
            try:
                os.makedirs(target_dir, exist_ok=True)
            except Exception as e:
                QMessageBox.critical(self, "Directory Error", f"Could not create Local Playlist Dest:\n{e}")
                return

        out_path = os.path.join(target_dir, safe_name)
        if os.path.exists(out_path):
            reply = QMessageBox.question(
                self, "Overwrite Playlist?",
                f"'{safe_name}' already exists in:\n{target_dir}\n\nOverwrite it?",
                QMessageBox.StandardButton.Yes | QMessageBox.StandardButton.No
            )
            if reply == QMessageBox.StandardButton.No:
                return

        prefix = self.in_pl_dap_prefix.text().strip().strip("/\\")

        lines = ["#EXTM3U"]
        for rel_path in selected_tracks:
            norm_rel = rel_path.replace("\\", "/")
            full_rel = f"{prefix}/{norm_rel}" if prefix else norm_rel
            lines.append(full_rel)

        try:
            with open(out_path, "wb") as f:
                content = "\r\n".join(lines) + "\r\n"
                f.write(content.encode("utf-8"))
        except Exception as e:
            QMessageBox.critical(self, "Write Error", f"Failed to write playlist:\n{e}")
            return

        self.player_tab_loaded = False
        self.log(f"Saved playlist: {out_path} ({len(selected_tracks)} tracks)")
        QMessageBox.information(
            self, "Playlist Created",
            f"Created '{safe_name}' with {len(selected_tracks)} tracks at:\n{out_path}"
        )

    # ==========================================
    # DIRECTORY CONFIGURATION METHODS
    # ==========================================
    def update_settings_from_ui(self):
        self.settings["source_dir"] = self.in_src_dir.text().strip()
        self.settings["dap_dir"] = self.in_dap_dir.text().strip()
        self.settings["backup_dir"] = self.in_bak_dir.text().strip()
        self.settings["playlist_dir"] = self.in_playlist_dir.text().strip()
        if hasattr(self, "in_pl_dap_prefix"):
            self.settings["dap_music_prefix"] = self.in_pl_dap_prefix.text().strip()
        self.save_config()

    def browse_src(self):
        path = QFileDialog.getExistingDirectory(self, "Select Source Library", self.settings["source_dir"])
        if path:
            self.in_src_dir.setText(path)
            self.playlist_tracks_loaded = False
            self.art_tab_loaded = False
            self.tag_tab_loaded = False
            self.player_tab_loaded = False

    def browse_dap(self):
        path = QFileDialog.getExistingDirectory(self, "Select DAP Destination", self.settings["dap_dir"])
        if path:
            self.in_dap_dir.setText(path)

    def browse_bak(self):
        path = QFileDialog.getExistingDirectory(self, "Select Backup Destination", self.settings["backup_dir"])
        if path:
            self.in_bak_dir.setText(path)

    def browse_playlist_dir(self):
        path = QFileDialog.getExistingDirectory(self, "Select Local Playlist Destination", self.settings.get("playlist_dir", ""))
        if path:
            self.in_playlist_dir.setText(path)

    # ==========================================
    # LIBRARY MANAGEMENT METHODS
    # ==========================================
    def get_mount_point(self, path):
        """Find the physical mount point for a given directory path safely, using df for accuracy on Linux."""
        path = os.path.realpath(path)
        
        try:
            proc = subprocess.run(['df', '--output=target', path], capture_output=True, text=True)
            if proc.returncode == 0:
                lines = proc.stdout.strip().split('\n')
                if len(lines) >= 2:
                    return lines[-1].strip()
        except Exception:
            pass
            
        while not os.path.ismount(path):
            parent = os.path.dirname(path)
            if parent == path:
                break
            path = parent
        return path

    def clean_name(self, name, is_file=True):
        new_name = name
        
        if "default:" in new_name:
            new_name = new_name.split("default:")[-1]
            
        if is_file and new_name.endswith(".mp3.mp3"):
            new_name = new_name[:-4]
            
        new_name = new_name.replace(":", "-")
        new_name = re.sub(r'[<>"|?*\\＂“”？\[\]]', '', new_name)
        new_name = re.sub(r'(?i) *#*subscribe *', '', new_name)
        new_name = re.sub(r'^(\d+ - )\d+ - ', r'\1', new_name)
        new_name = re.sub(r'^(\d+ - )\d+\. ', r'\1', new_name)
        new_name = re.sub(r'^(\d+)\. ', r'\1 - ', new_name)
        new_name = re.sub(r' +', ' ', new_name)
        
        if is_file:
            new_name = re.sub(r' \.mp3$', '.mp3', new_name)
            base, ext = os.path.splitext(new_name)
            new_name = base.rstrip(" .") + ext
        else:
            new_name = new_name.rstrip(" .")
            
        return new_name

    def clean_library(self):
        src_dir = self.settings.get("source_dir", "")
        if not src_dir or not os.path.exists(src_dir):
            QMessageBox.critical(self, "Error", f"Source directory not found:\n{src_dir}")
            return

        reply = QMessageBox.question(self, "Confirm Cleanup", 
                                     f"Scan and clean invalid characters, junk text, and formatting errors in:\n{src_dir}?",
                                     QMessageBox.StandardButton.Yes | QMessageBox.StandardButton.No)
        if reply == QMessageBox.StandardButton.No:
            return

        prog_win = ProgressWindow("Cleaning Library Filenames", self)
        prog_win.show()
        prog_win.log("Scanning and cleaning library filenames...\n")
        rename_count = 0

        for root, dirs, files in os.walk(src_dir, topdown=False):
            for name in files:
                new_name = self.clean_name(name, is_file=True)
                if name != new_name:
                    src = os.path.join(root, name)
                    dst = os.path.join(root, new_name)
                    if not os.path.exists(dst):
                        os.rename(src, dst)
                        rename_count += 1
                        prog_win.log(f"Renamed File: {new_name}")

            for name in dirs:
                new_name = self.clean_name(name, is_file=False)
                if name != new_name:
                    src = os.path.join(root, name)
                    dst = os.path.join(root, new_name)
                    if not os.path.exists(dst):
                        os.rename(src, dst)
                        rename_count += 1
                        prog_win.log(f"Renamed Dir: {new_name}")

        prog_win.log(f"\nSanitization complete! {rename_count} items renamed.")
        prog_win.mark_done()
        prog_win.exec()
        self.playlist_tracks_loaded = False
        self.art_tab_loaded = False
        self.tag_tab_loaded = False
        self.player_tab_loaded = False

    def fix_track_numbers(self):
        src_dir = self.settings.get("source_dir", "")
        if not src_dir or not os.path.exists(src_dir):
            QMessageBox.critical(self, "Error", f"Source directory not found:\n{src_dir}")
            return

        reply = QMessageBox.question(self, "Confirm Track Fix", 
                                     f"Scan all MP3 files in:\n{src_dir}\nand update ID3 track numbers based on filenames?",
                                     QMessageBox.StandardButton.Yes | QMessageBox.StandardButton.No)
        if reply == QMessageBox.StandardButton.No:
            return

        prog_win = ProgressWindow("Fixing Track Numbers", self)
        prog_win.show()
        prog_win.log("Scanning files and updating track metadata...\n")
        
        updated_count = 0

        for root, dirs, files in os.walk(src_dir):
            for name in files:
                if not name.lower().endswith('.mp3'):
                    continue
                
                match = re.match(r'^(\d+)', name)
                if match:
                    track_num = str(int(match.group(1))).zfill(2)
                    filepath = os.path.join(root, name)
                    
                    try:
                        audio = MP3(filepath, ID3=ID3)
                        if audio.tags is None:
                            audio.add_tags()
                        
                        audio.tags.delall("TRCK")
                        audio.tags.add(TRCK(encoding=3, text=track_num))
                        audio.save(v2_version=3)
                        
                        prog_win.log(f"Updated: {name} -> Track {track_num}")
                        updated_count += 1
                    except Exception as e:
                        prog_win.log(f"Error updating {name}: {e}")

        prog_win.log(f"\nTask complete! {updated_count} track numbers updated.")
        prog_win.mark_done()
        prog_win.exec()

    def run_rsync(self, src, dest, device_name):
        src_dir = os.path.abspath(src)
        
        prog_win = ProgressWindow(f"Syncing to {device_name}", self)
        prog_win.show()
        prog_win.log(f"Starting strict one-way sync from:\n{src_dir}/\nTo:\n{dest}\n")
        prog_win.log("-" * 50 + "\n")

        cmd = ["rsync", "-rtv", "--size-only", "--delete", f"{src_dir}/", dest]
        
        process = subprocess.Popen(cmd, stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True)
        for line in process.stdout:
            prog_win.log(line.strip())
        process.wait()

        if process.returncode == 0:
            prog_win.log(f"\nSync to {device_name} completed successfully!")
            prog_win.mark_done()
            prog_win.exec()
            
            mount_point = self.get_mount_point(dest)
            is_removable = any(x in dest for x in ["/run/media/", "/media/", "/mnt/"])
            
            if mount_point not in ["/", "/home"] or is_removable:
                target_to_unmount = mount_point if mount_point not in ["/", "/home"] else dest
                
                reply = QMessageBox.question(self, "Unmount Device", 
                                             f"Do you want to safely disconnect (unmount) the {device_name}?",
                                             QMessageBox.StandardButton.Yes | QMessageBox.StandardButton.No)
                if reply == QMessageBox.StandardButton.Yes:
                    self.log(f"Unmounting {device_name}...")
                    umount_proc = subprocess.run(["umount", target_to_unmount], capture_output=True, text=True)
                    if umount_proc.returncode == 0:
                        QMessageBox.information(self, "Safe to Remove", f"The {device_name} disconnected safely. You can unplug it.")
                        self.log(f"{device_name} disconnected safely.")
                    else:
                        QMessageBox.warning(self, "Unmount Error", f"Could not unmount the {device_name}. It might be in use.\n{umount_proc.stderr}")
                        self.log("Unmount failed.")
        else:
            prog_win.log(f"\n[ERROR] Rsync encountered an issue syncing to {device_name} (Code: {process.returncode}).")
            prog_win.mark_done()
            prog_win.exec()

    def sync_to_dap(self):
        src_dir = self.settings.get("source_dir", "")
        dap_dest = self.settings.get("dap_dir", "")
        
        if not src_dir or not os.path.isdir(src_dir):
            QMessageBox.warning(self, "Error", "Invalid Source Directory configured.")
            return
            
        if not dap_dest or not os.path.isdir(dap_dest):
            QMessageBox.warning(self, "Not Mounted", f"DAP Directory not found or not mounted:\n{dap_dest}")
            return
            
        self.run_rsync(src_dir, dap_dest, "DAP")

    def sync_playlists_to_dap(self):
        pl_dir = self.settings.get("playlist_dir", "").strip()
        dap_dest = self.settings.get("dap_dir", "").strip()

        if not pl_dir or not os.path.isdir(pl_dir):
            QMessageBox.warning(self, "Error", f"Local Playlist Dest directory not found:\n{pl_dir}")
            return

        if not dap_dest or not os.path.isdir(dap_dest):
            QMessageBox.warning(self, "Not Mounted", f"DAP Directory not found or not mounted:\n{dap_dest}")
            return

        playlist_files = [
            f for f in sorted(os.listdir(pl_dir), key=str.lower)
            if os.path.isfile(os.path.join(pl_dir, f)) and f.lower().endswith((".m3u", ".m3u8"))
        ]

        if not playlist_files:
            QMessageBox.information(self, "No Playlists Found", f"No .m3u or .m3u8 files found in:\n{pl_dir}")
            return

        mount_point = self.get_mount_point(dap_dest)
        dap_root = mount_point if mount_point not in ["/", "/home"] else dap_dest

        prog_win = ProgressWindow("Syncing Playlists to DAP Root", self)
        prog_win.show()
        prog_win.log(f"Copying playlists from:\n{pl_dir}\nTo DAP root:\n{dap_root}\n")
        prog_win.log("-" * 50 + "\n")

        copied_count = 0
        for fname in playlist_files:
            src_file = os.path.join(pl_dir, fname)
            dst_file = os.path.join(dap_root, fname)
            try:
                shutil.copy2(src_file, dst_file)
                prog_win.log(f"Copied: {fname}")
                copied_count += 1
            except Exception as e:
                prog_win.log(f"[ERROR] Failed to copy {fname}: {e}")

        prog_win.log(f"\nCopied {copied_count} of {len(playlist_files)} playlist(s) to DAP root.")
        prog_win.mark_done()
        prog_win.exec()

        is_removable = any(x in dap_dest for x in ["/run/media/", "/media/", "/mnt/"])
        if mount_point not in ["/", "/home"] or is_removable:
            target_to_unmount = mount_point if mount_point not in ["/", "/home"] else dap_dest
            reply = QMessageBox.question(
                self, "Unmount Device",
                "Do you want to safely disconnect (unmount) the DAP?",
                QMessageBox.StandardButton.Yes | QMessageBox.StandardButton.No
            )
            if reply == QMessageBox.StandardButton.Yes:
                self.log("Unmounting DAP...")
                umount_proc = subprocess.run(["umount", target_to_unmount], capture_output=True, text=True)
                if umount_proc.returncode == 0:
                    QMessageBox.information(self, "Safe to Remove", "The DAP disconnected safely. You can unplug it.")
                    self.log("DAP disconnected safely.")
                else:
                    QMessageBox.warning(self, "Unmount Error", f"Could not unmount the DAP. It might be in use.\n{umount_proc.stderr}")
                    self.log("Unmount failed.")

    def sync_to_backup(self):
        src_dir = self.settings.get("source_dir", "")
        backup_dest = self.settings.get("backup_dir", "")
        
        if not src_dir or not os.path.isdir(src_dir):
            QMessageBox.warning(self, "Error", "Invalid Source Directory configured.")
            return
            
        if not backup_dest:
            QMessageBox.warning(self, "Error", "Backup Directory is empty.")
            return

        try:
            os.makedirs(backup_dest, exist_ok=True)
        except Exception:
            QMessageBox.warning(self, "Not Mounted", f"Cannot access or create Backup Directory:\n{backup_dest}\nMake sure the drive is connected.")
            return

        self.run_rsync(src_dir, backup_dest, "Backup Drive")

    # ==========================================
    # DOWNLOADER METHODS
    # ==========================================
    def toggle_tags(self, state):
        is_checked = (state == Qt.CheckState.Checked.value)
        self.tag_container.setEnabled(is_checked)
        
        if is_checked and not self.in_artist.text() and not self.in_album.text():
            self.auto_fill()

    def clear_artwork(self):
        for i in reversed(range(self.art_layout.count())): 
            widget = self.art_layout.itemAt(i).widget()
            if widget:
                widget.setParent(None)
        self.art_buttons.clear()
        self.selected_art_url = None

    def add_art_option(self, url, pixmap, label_text):
        if pixmap is None or pixmap.isNull() or pixmap.width() == 0:
            return

        btn = QPushButton()
        btn.setIcon(QIcon(pixmap))
        btn.setIconSize(QSize(160, 160))
        btn.setFixedSize(160, 160)
        btn.setCursor(Qt.CursorShape.PointingHandCursor)
        
        vbox = QVBoxLayout()
        vbox.addWidget(btn)
        lbl = QLabel(label_text)
        lbl.setAlignment(Qt.AlignmentFlag.AlignCenter)
        vbox.addWidget(lbl)
        
        cell = QWidget()
        cell.setLayout(vbox)
        self.art_layout.addWidget(cell)
        self.art_buttons.append(btn)
        
        btn.clicked.connect(lambda checked, u=url, b=btn: self.select_art(u, b))
        
        if self.selected_art_url is None:
            self.select_art(url, btn)

    def select_art(self, url, btn):
        self.selected_art_url = url
        for b in self.art_buttons:
            b.setStyleSheet("")
        btn.setStyleSheet("border: 3px solid #0078D7; background-color: #cce8ff;")

    def log(self, text):
        self.lbl_status.setText(text)
        QApplication.processEvents()

    def auto_fill(self):
        urls = [u.strip() for u in self.url_input.toPlainText().split('\n') if u.strip()]
        if not urls:
            self.log("Paste a URL first before auto-detecting.")
            return
            
        url = urls[0]
        self.btn_autofill.setEnabled(False)
        self.btn_autofill.setText("Detecting...")
        self.log("Fetching metadata from YouTube...")
        self.clear_artwork()
        QApplication.processEvents()

        cmd = [
            "yt-dlp",
            "--print", "%(artist)s|%(album)s|%(release_year)s|%(upload_date)s|%(title)s|%(uploader)s|%(thumbnail)s",
            "--no-warnings",
            "-I", "1"
        ]
        if self.chk_cookies.isChecked():
            cmd.extend(["--cookies-from-browser", "firefox"])
        cmd.append(url)
        
        yt_thumb_url = None
        
        try:
            process = subprocess.run(cmd, capture_output=True, text=True, timeout=25)
            if process.returncode == 0 and process.stdout.strip():
                output = process.stdout.strip().split('\n')[0]
                parts = output.split('|')
                
                if len(parts) >= 7:
                    artist, album, release_year, upload_date, title, uploader, yt_thumb_url = parts[:7]
                    
                    artist = artist if artist != 'NA' else ''
                    album = album if album != 'NA' else ''
                    title = title if title != 'NA' else ''
                    uploader = uploader if uploader != 'NA' else ''
                    yt_thumb_url = yt_thumb_url if yt_thumb_url != 'NA' else None
                    
                    year = release_year if release_year and release_year != 'NA' else (upload_date[:4] if upload_date and upload_date != 'NA' else '')
                    
                    if not album and ' - ' in title:
                        split_title = title.split(' - ', 1)
                        if not artist:
                            artist = split_title[0].strip()
                        album = split_title[1].strip()
                        
                    if not album:
                        album = title
                    if not artist:
                        artist = uploader
                        
                    junk_patterns = [
                        r'(?i)\(full album\)', r'(?i)\[full album\]',
                        r'(?i)\(official audio\)', r'(?i)\[official audio\]',
                        r'(?i)\(official video\)', r'(?i)\[official video\]',
                        r'(?i)\(album stream\)', r'(?i)full ep'
                    ]
                    for pattern in junk_patterns:
                        album = re.sub(pattern, '', album)
                    album = album.strip()

                    if not self.in_artist.text():
                        self.in_artist.setText(artist)
                    if not self.in_album.text():
                        self.in_album.setText(album)
                    if not self.in_year.text():
                        self.in_year.setText(year)
            else:
                err_msg = (process.stderr or "").strip().splitlines()
                if err_msg:
                    self.log(f"yt-dlp notice: {err_msg[-1][:90]}")
        except Exception as e:
            self.log(f"Metadata fetch error: {e}")
            
        artist_clean = self.in_artist.text().strip()
        album_clean = self.in_album.text().strip()
        
        self.log("Searching for artwork...")
        QApplication.processEvents()

        headers = {'User-Agent': 'Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 Chrome/130.0.0.0 Safari/537.36'}

        # 1. Deezer Album Search
        if artist_clean or album_clean:
            query = urllib.parse.quote(f"{artist_clean} {album_clean}".strip())
            deezer_url = f"https://api.deezer.com/search/album?q={query}&limit=3"
            try:
                req = urllib.request.Request(deezer_url, headers=headers)
                with urllib.request.urlopen(req, timeout=8) as response:
                    data = json.loads(response.read().decode())
                    for idx, item in enumerate(data.get('data', [])):
                        thumb_url = item.get('cover_medium')
                        big_url = item.get('cover_xl') or item.get('cover_big')
                        if thumb_url and big_url:
                            pixmap, _ = self.fetch_pixmap_from_url(thumb_url, headers)
                            if pixmap:
                                self.add_art_option(big_url, pixmap, f"Deezer {idx+1}")
            except Exception:
                pass

        # 2. iTunes Search API Fallback
        if not self.art_buttons and (artist_clean or album_clean):
            query = urllib.parse.quote(f"{artist_clean} {album_clean}".strip())
            itunes_url = f"https://itunes.apple.com/search?term={query}&entity=album&limit=3"
            try:
                req = urllib.request.Request(itunes_url, headers=headers)
                with urllib.request.urlopen(req, timeout=8) as response:
                    data = json.loads(response.read().decode())
                    for idx, item in enumerate(data.get('results', [])):
                        art_100 = item.get('artworkUrl100')
                        if art_100:
                            big_url = art_100.replace("100x100bb", "600x600bb")
                            pixmap, _ = self.fetch_pixmap_from_url(art_100, headers)
                            if pixmap:
                                self.add_art_option(big_url, pixmap, f"iTunes {idx+1}")
            except Exception:
                pass

        # 3. YouTube Thumbnail Fallback (with automatic WebP -> JPG conversion)
        if yt_thumb_url:
            pixmap, resolved_url = self.fetch_pixmap_from_url(yt_thumb_url, headers)
            if pixmap:
                if pixmap.width() > pixmap.height():
                    size = min(pixmap.width(), pixmap.height())
                    offset = (pixmap.width() - size) // 2
                    pixmap = pixmap.copy(offset, 0, size, size)
                self.add_art_option(resolved_url, pixmap, "YouTube")

        if not self.art_buttons:
            self.log("No artwork found (check Artist/Album fields or network).")
        else:
            self.log("Ready")
            
        self.btn_autofill.setText("Auto-Detect Info and Artwork from URL")
        self.btn_autofill.setEnabled(True)

    def embed_tags(self, file_path, artist, album, year, cover_path, track_num=None, title=None, genre=None):
        try:
            audio = MP3(file_path, ID3=ID3)
        except Exception:
            return

        if audio.tags is None:
            try:
                audio.add_tags()
            except Exception:
                pass
                
        audio.tags.delall("COMM")

        if artist:
            audio.tags.delall("TPE1")
            audio.tags.add(TPE1(encoding=3, text=artist))
        if album:
            audio.tags.delall("TALB")
            audio.tags.add(TALB(encoding=3, text=album))
        if year:
            audio.tags.delall("TYER")
            audio.tags.add(TYER(encoding=3, text=year))
        if genre:
            audio.tags.delall("TCON")
            audio.tags.add(TCON(encoding=3, text=genre))
            
        if track_num:
            audio.tags.delall("TRCK")
            audio.tags.add(TRCK(encoding=3, text=str(track_num)))
        if title:
            audio.tags.delall("TIT2")
            audio.tags.add(TIT2(encoding=3, text=title))

        if cover_path and os.path.exists(cover_path):
            audio.tags.delall("APIC") 
            try:
                with open(cover_path, 'rb') as img_data:
                    audio.tags.add(
                        APIC(
                            encoding=3,
                            mime='image/jpeg',
                            type=3, 
                            desc='Front Cover', 
                            data=img_data.read()
                        )
                    )
            except Exception:
                pass
        
        try:
            audio.save(v2_version=3)
        except Exception:
            pass

    def start_process(self):
        urls = [u.strip() for u in self.url_input.toPlainText().split('\n') if u.strip()]
        if not urls:
            return

        self.btn_download.setEnabled(False)
        self.url_input.setEnabled(False)

        use_cookies = self.chk_cookies.isChecked()
        apply_tags = self.chk_tags.isChecked()
        artist = self.in_artist.text().strip()
        album = self.in_album.text().strip()
        year = self.in_year.text().strip()
        genre = self.in_genre.text().strip()

        global_cover_path = None

        if apply_tags and (artist or album or self.selected_art_url):
            if self.selected_art_url:
                self.log("Downloading and preparing selected artwork...")
                QApplication.processEvents()
                try:
                    global_cover_path = os.path.join(self.save_dir, "temp_global_cover.jpg")
                    headers = {'User-Agent': 'Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 Chrome/130.0.0.0 Safari/537.36'}
                    req = urllib.request.Request(self.selected_art_url, headers=headers)
                    raw_data = urllib.request.urlopen(req, timeout=10).read()
                    
                    img = QImage()
                    if img.loadFromData(raw_data):
                        size = min(img.width(), img.height())
                        offset_x = (img.width() - size) // 2
                        offset_y = (img.height() - size) // 2
                        img = img.copy(offset_x, offset_y, size, size)
                        img = img.scaled(500, 500, Qt.AspectRatioMode.IgnoreAspectRatio, Qt.TransformationMode.SmoothTransformation)
                        img.save(global_cover_path, "JPEG", 100)
                    else:
                        global_cover_path = None
                except Exception as e:
                    global_cover_path = None
                    QMessageBox.warning(self, "Artwork Error", f"Failed to download artwork prior to tagging.\n{e}")

        for url in urls:
            self.log(f"Downloading: {url}")
            QApplication.processEvents()
            
            yt_args = [
                "yt-dlp",
                "-f", "bestaudio/best",
                "--extract-audio",
                "--audio-format", "mp3",
                "--audio-quality", "0",
                "--add-metadata",
                "--split-chapters",
                "--match-filter", "title !~=? (?i)Abstract Beauty",
                "-o", f"chapter:%(artist|uploader)s/%(album|title)s/chapter_tmp_%(section_number)02d - %(section_title)s.%(ext)s",
                "-o", f"%(artist|uploader)s/%(album|title)s/%(autonumber)02d - %(title)s.%(ext)s"
            ]

            if not apply_tags:
                yt_args.append("--embed-thumbnail")

            if use_cookies:
                yt_args.extend(["--cookies-from-browser", "firefox"])
                
            yt_args.append(url)

            os.chdir(self.save_dir)
            process = subprocess.Popen(yt_args, stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True)
            for line in process.stdout:
                self.log(line.strip())
            process.wait()

            if process.returncode != 0:
                self.log(f"Warning: yt-dlp reported an error for {url}. Attempting to tag downloaded files anyway...")
                QApplication.processEvents()

            mp3_files = glob.glob("**/*.mp3", recursive=True)
            if not mp3_files:
                continue
            
            latest_mp3 = max(mp3_files, key=os.path.getctime)
            target_dir = os.path.dirname(os.path.abspath(latest_mp3))
            os.chdir(target_dir)

            full_files = [f for f in os.listdir() if f.endswith(".mp3") and not f.startswith("chapter_tmp_")]
            chapter_files = [f for f in os.listdir() if f.startswith("chapter_tmp_")]

            if chapter_files:
                self.log("Renaming auto-split chapters...")
                for f in chapter_files:
                    os.rename(f, f.replace("chapter_tmp_", ""))
                if full_files:
                    os.remove(full_files[0])
            elif full_files:
                reply = QMessageBox.question(self, "No Chapters Found", 
                                             "No official chapters detected. Paste tracklist to split manually?",
                                             QMessageBox.StandardButton.Yes | QMessageBox.StandardButton.No)
                if reply == QMessageBox.StandardButton.Yes:
                    dialog = TracklistDialog(self)
                    if dialog.exec() and dialog.tracklist:
                        self.log("Slicing MP3...")
                        lines = dialog.tracklist.split('\n')
                        tracks = []
                        for line in lines:
                            match = re.search(r'(\d{1,2}:\d{2}(?::\d{2})?)', line)
                            if match:
                                timestamp = match.group(1)
                                title = line.replace(timestamp, '').strip()
                                title = re.sub(r'^[-\s:]+|[-\s:]+$', '', title).replace('/', '-').replace('"', '')
                                if 'abstract beauty' in title.lower(): continue
                                tracks.append((timestamp, title))
                        
                        if tracks:
                            full_file = full_files[0]
                            for i in range(len(tracks)):
                                start = tracks[i][0]
                                t_title = tracks[i][1]
                                cmd = ['ffmpeg', '-y', '-i', full_file, '-ss', start]
                                if i < len(tracks) - 1:
                                    cmd.extend(['-to', tracks[i+1][0]])
                                out_name = f"{i+1:02d} - {t_title}.mp3"
                                cmd.extend(['-c', 'copy', out_name])
                                subprocess.run(cmd, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
                            os.remove(full_file)

            for file in glob.glob("*Abstract Beauty*.mp3", recursive=True):
                os.remove(file)

            for file in glob.glob("*.mp3"):
                try:
                    audio = MP3(file, ID3=ID3)
                    if audio.tags:
                        audio.tags.delall("COMM")
                        audio.save(v2_version=3)
                except Exception:
                    pass

            if apply_tags and (artist or album):
                self.log("Applying custom tags and artwork to files...")
                QApplication.processEvents()
                
                for file in glob.glob("*.mp3"):
                    basename = os.path.basename(file)
                    match = re.match(r'^(\d+)\s*-\s*(.+)\.mp3$', basename)
                    if match:
                        track_num = match.group(1)
                        title = match.group(2)
                    else:
                        track_num = None
                        title = basename[:-4]
                        
                    self.embed_tags(file, artist, album, year, global_cover_path, track_num, title, genre)

                dest_artist = artist if artist else "Unknown Artist"
                dest_album = album if album else "Unknown Album"
                
                safe_artist = re.sub(r'[\\/*?:"<>|]', "", dest_artist).strip()
                safe_album = re.sub(r'[\\/*?:"<>|]', "", dest_album).strip()
                
                final_dir = os.path.join(self.save_dir, safe_artist, safe_album)
                os.makedirs(final_dir, exist_ok=True)
                
                self.log("Moving files to appropriate Artist/Album folder...")
                QApplication.processEvents()

                for file in glob.glob("*.mp3"):
                    src = os.path.abspath(file)
                    dst = os.path.abspath(os.path.join(final_dir, file))
                    if src != dst:
                        shutil.move(src, dst)
                        
                os.chdir(self.save_dir)
                
                try:
                    if target_dir != final_dir:
                        if not os.listdir(target_dir):
                            os.rmdir(target_dir)
                        parent_dir = os.path.dirname(target_dir)
                        if not os.listdir(parent_dir) and parent_dir != self.save_dir:
                            os.rmdir(parent_dir)
                except Exception:
                    pass
            else:
                os.chdir(self.save_dir)

        if global_cover_path and os.path.exists(global_cover_path):
            os.remove(global_cover_path)

        self.log("All tasks complete. Ready for next batch.")
        self.btn_download.setEnabled(True)
        self.url_input.setEnabled(True)
        self.url_input.clear()
        self.clear_artwork()
        self.in_artist.clear()
        self.in_album.clear()
        self.in_year.clear()
        self.in_genre.clear()

if __name__ == "__main__":
    app = QApplication(sys.argv)
    app.setStyle("Fusion")
    window = DownloaderApp()
    window.show()
    sys.exit(app.exec())
EOF

# ==========================================
# 2. CHECK DEPENDENCIES
# ==========================================
MISSING_BIN=()
for cmd in python3 yt-dlp ffmpeg rsync; do
    if ! command -v "$cmd" >/dev/null 2>&1; then
        MISSING_BIN+=("$cmd")
    fi
done

MISSING_PY=()
if command -v python3 >/dev/null 2>&1; then
    python3 -c "import PyQt6.QtWidgets, PyQt6.QtMultimedia" 2>/dev/null || MISSING_PY+=("PyQt6")
    python3 -c "import mutagen" 2>/dev/null || MISSING_PY+=("mutagen")
fi

if [ ${#MISSING_BIN[@]} -gt 0 ] || [ ${#MISSING_PY[@]} -gt 0 ]; then
    MSG="Missing required dependencies to run GoByteGo Music Manager:\n"
    if [ ${#MISSING_BIN[@]} -gt 0 ]; then
        MSG+="\nSystem packages: ${MISSING_BIN[*]}"
    fi
    if [ ${#MISSING_PY[@]} -gt 0 ]; then
        MSG+="\nPython modules: ${MISSING_PY[*]}"
    fi
    MSG+="\n\nInstall the missing dependencies and run this launcher again."

    echo -e "$MSG" >&2
    if command -v zenity >/dev/null 2>&1; then
        zenity --error --title="Missing Dependencies" --text="$MSG" 2>/dev/null || true
    elif command -v yad >/dev/null 2>&1; then
        yad --error --title="Missing Dependencies" --text="$MSG" 2>/dev/null || true
    fi
    exit 1
fi

# ==========================================
# 3. FIRST-RUN WELCOME POPUP
# ==========================================
if [ ! -f "$CONFIG_FILE" ]; then
    WELCOME_TEXT="Thank you for downloading GoByteGo Music Manager!\n\nBefore getting started, please go to the Settings tab and set up your music file paths."
    if command -v zenity >/dev/null 2>&1; then
        zenity --info --title="Welcome to GoByteGo Music Manager" --text="$WELCOME_TEXT" --width=420 2>/dev/null || true
    else
        python3 -c "
import sys
from PyQt6.QtWidgets import QApplication, QMessageBox
app = QApplication(sys.argv)
QMessageBox.information(
    None,
    'Welcome to GoByteGo Music Manager',
    'Thank you for downloading GoByteGo Music Manager!\n\nBefore getting started, please go to the Settings tab and set up your music file paths.'
)
"
    fi
fi

# ==========================================
# 4. LAUNCH THE APPLICATION
# ==========================================
exec python3 "$APP_FILE"
