# Aero_Cheeks_v1_MuffinCheeks_Concept.
A Godot remake of Aero Fighters but with wholesome fun loving muffins!
; Godot project.godot
config_version=5

[application]

config/name="Aero Cheeks"
config/description="Cosmic Muffin Shmup - One Muffin. One Mission."
config/version="1.0.0"
run/main_scene="res://main.tscn"
config/features=PackedStringArray("4.4", "Forward Plus")
config/icon="res://assets/sprites/muffin_cheeks_icon.png"

[display]

window/size/viewport_width=640
window/size/viewport_height=480
window/size/window_width_override=1280
window/size/window_height_override=960
window/stretch/mode="canvas_items"
window/stretch/aspect="expand"

[rendering]

textures/default_texture_filter=0  ; Nearest for pixel art
environment/default_clear_color=Color(0.1, 0.0, 0.15, 1)  ; Deep cosmic purple

[audio]

buses/default_bus_layout="res://default_bus_layout.tres"

[input]

shoot={
"deadzone": 0.5,
"events": [Object(InputEventKey,"keycode":32, "pressed":true), Object(InputEventKey,"keycode":90, "pressed":true)]
}
missile={
"deadzone": 0.5,
"events": [Object(InputEventKey,"keycode":88, "pressed":true)]
}

extends Node

const SAVE_PATH = "user://aerocheeks_save.dat"

var high_score := 0
var total_muffin_coins := 0
var unlocked_fighters := ["muffin_jet"]

func _ready():
    load_game()

func save_game():
    var save_dict = {
        "high_score": high_score,
        "total_muffin_coins": total_muffin_coins,
        "unlocked_fighters": unlocked_fighters
    }
    var file = FileAccess.open(SAVE_PATH, FileAccess.WRITE)
    if file:
        file.store_var(save_dict)

func load_game():
    if not FileAccess.file_exists(SAVE_PATH):
        save_game()
        return
    var file = FileAccess.open(SAVE_PATH, FileAccess.READ)
    if file:
        var data = file.get_var()
        if data:
            high_score = data.get("high_score", 0)
            total_muffin_coins = data.get("total_muffin_coins", 0)
            unlocked_fighters = data.get("unlocked_fighters", ["muffin_jet"])

func check_new_high_score(current_score: int):
    if current_score > high_score:
        high_score = current_score
        save_game()
        return true
    return false

func game_over():
    SaveSystem.check_new_high_score(score)
    get_tree().change_scene_to_file("res://ui/game_over.tscn")

func end_credits():
    SaveSystem.check_new_high_score(score)
    get_tree().change_scene_to_file("res://cutscenes/credits.tscn")

extends Control

@onready var grid = $GridContainer

func _ready():
    # Connect all buttons
    for child in grid.get_children():
        if child is TextureButton:
            child.pressed.connect(_on_fighter_selected.bind(child.name.to_lower()))

func _on_fighter_selected(fighter_id: String):
    GameManager.selected_fighter = fighter_id
    AudioManager.play_sfx("select")
    get_tree().change_scene_to_file("res://levels/level_1.tscn")

# Example button setup in _ready() or Editor
func setup_buttons():
    # Button names should match fighter scene filenames without .tscn
    pass

extends CanvasLayer

@onready var scroll_container = $ScrollContainer
@onready var animation_player = $AnimationPlayer
@onready var baker_image = $TextureRect

func _ready():
    AudioManager.play_bgm(0)  # Credits music
    baker_image.texture = preload("res://assets/sprites/baker_of_trillions.png")  # Use your second image
    start_credits_scroll()

func start_credits_scroll():
    animation_player.play("credits_scroll")
    # Auto return to menu after scroll
    await get_tree().create_timer(45.0).timeout
    return_to_menu()

func return_to_menu():
    get_tree().change_scene_to_file("res://main.tscn")

# AnimationPlayer "credits_scroll" animation:
# Move ScrollContainer content from bottom to top over 40 seconds

extends VBoxContainer

func _ready():
    # Populate credits
    add_label("AERO CHEEKS")
    add_label("One Muffin. One Mission.")
    add_label("")
    add_label("Inspired by Aero Fighters")
    add_label("Muffin Cheeks Cosmic Bakery")
    add_label("")
    add_label("BAKER OF TRILLIONS")
    add_label("The Legendary Edition")
    add_label("")
    add_label("Created with ❤️ for the Muffin Mob")
    add_label("Bake. Create. Elevate.")

[gd_scene load_steps=5 format=3 uid="uid://mainmenu"]

[node name="MainMenu" type="Control"]
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2

[node name="Background" type="TextureRect" parent="."]
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
texture = preload("res://assets/backgrounds/menu_cosmic.png")  # Use your muffin cosmic image
expand_mode = 1

[node name="Title" type="Label" parent="."]
layout_mode = 1
anchors_preset = 5
anchor_left = 0.5
anchor_right = 0.5
offset_left = -300
offset_right = 300
offset_top = 80
text = "AERO CHEEKS"
horizontal_alignment = 1
vertical_alignment = 1
theme_override_font_sizes/font_size = 120
theme_override_colors/font_color = Color(0.95, 0.75, 0.1, 1)  # Gold

[node name="VBoxContainer" type="VBoxContainer" parent="."]
layout_mode = 1
anchors_preset = 8
anchor_left = 0.5
anchor_top = 0.5
anchor_right = 0.5
anchor_bottom = 0.5
offset_left = -150
offset_top = -50
offset_right = 150
offset_bottom = 150
theme_override_constants/separation = 20

[node name="StartButton" type="Button" parent="VBoxContainer"]
text = "START GAME"
theme_override_font_sizes/font_size = 48

[node name="FighterSelectButton" type="Button" parent="VBoxContainer"]
text = "SELECT FIGHTER"
theme_override_font_sizes/font_size = 48

[node name="QuitButton" type="Button" parent="VBoxContainer"]
text = "QUIT"
theme_override_font_sizes/font_size = 48

extends Control

func _ready():
    $VBoxContainer/StartButton.pressed.connect(_on_start)
    $VBoxContainer/FighterSelectButton.pressed.connect(_on_fighter_select)
    $VBoxContainer/QuitButton.pressed.connect(get_tree().quit)

func _on_start():
    GameManager.current_level = 1
    get_tree().change_scene_to_file("res://levels/level_1.tscn")

func _on_fighter_select():
    get_tree().change_scene_to_file("res://ui/fighter_select.tscn")

extends Node2D

@export var powerup_scenes: Array[PackedScene] = []
@export var spawn_interval := 12.0

func _ready():
    $SpawnTimer.wait_time = spawn_interval
    $SpawnTimer.start()

func _on_spawn_timer_timeout():
    if randf() < 0.7:  # 70% chance to spawn
        var powerup = powerup_scenes[randi() % powerup_scenes.size()].instantiate()
        powerup.global_position = Vector2(randf_range(80, 560), -50)
        get_parent().add_child(powerup)

func _ready():
    collision_layer = 1
    collision_mask = 1 << 2 | 1 << 3 | 1 << 4 | 1 << 5  # Layers 3,4,5,6 (0-indexed)
    add_to_group("player")

# Aero Cheeks

**One Muffin. One Mission.**

Classic 80s vertical shoot 'em up reimagined with the legendary **Muffin Cheeks** cosmic bakery universe!

Pilot 6 powerful muffin jets — from the Golden Muffin Jet to the Baker of Trillions special forces. Blast through 7 hand-crafted levels filled with pastry enemies, candy clouds, and epic boss battles.

**Features:**
- 6 Unique Fighters with different weapons and side crafts
- 7 Levels with parallax scrolling cosmic bakery worlds
- Power-ups, missiles, and explosive muffin action
- Final Boss: The Baker of Trillions (Legendary Edition)
- Retro arcade feel with modern polish

**Controls:**
- Arrow Keys / WASD - Move
- Z / Space - Shoot
- X - Missile

**Bake. Create. Elevate.**

Made with love for the Muffin Mob.
