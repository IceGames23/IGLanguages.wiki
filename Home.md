# IGLanguages Wiki

Welcome to the **IGLanguages** Wiki! This guide will help you set up, configure, and use the plugin on your Minecraft server.

## 📚 What is IGLanguages?

**IGLanguages** is a powerful plugin designed to make your server multilingual. It allows you to:
- Provide messages in multiple languages (English, Portuguese, Spanish, etc.).
- Let players choose their preferred language.
- Automatically detect player language (when possible).
- Store data in **YAML**, **SQLite**, or **MySQL**.
- Integrate with **PlaceholderAPI** and **MiniMessage**.

---

## 🛠️ Installation

1.  **Download** the latest version of `IGLanguages.jar`.
2.  **Drop** it into your server's `plugins` folder.
3.  **Restart** your server.
4.  The plugin will generate a `config.yml` and a `langs` folder containing default language files.

> **Requirements:**
> - Java 11 or higher.
> - Minecraft 1.8+ (Use a fork like PandaSpigot for 1.8 that supports Java 11+).

---

## 🚀 Getting Started

### Setting Your Language

Players can change their language using the main command:

- `/lang set <language_code>`
  - *Example:* `/lang set pt_br` to switch to Brazilian Portuguese.
  - *Example:* `/lang set en_us` to switch to American English.

To see all available languages:
- `/lang list`

To automatically detect your client's language (if supported):
- `/lang auto`

---

## ⚙️ Configuration (`config.yml`)

The `config.yml` is the heart of the plugin. Here’s a breakdown of the most important settings:

| Setting | Description | Default |
| :--- | :--- | :--- |
| `defaultLang` | The language used if a player hasn't chosen one yet. | `en_us` |
| `storage` | Where player data is saved. Options: `yaml`, `sqlite`, `mysql`. | `yaml` |
| `translationCacheSize` | Improves performance by caching messages. | `500` |
| `firstJoinActions` | Commands/Actions to run when a player joins for the first time. | `[]` |

### Adding New Languages

1.  Go to the `plugins/IGLanguages/langs/` folder.
2.  Create a new folder for your language (e.g., `fr_fr` for French).
3.  Copy the files from `en_us` into your new folder.
4.  Translate the YAML files inside.
5.  Run `/lang reload` to apply changes.

---

## 📜 Commands & Permissions

| Command | Alias | Description | Permission |
| :--- | :--- | :--- | :--- |
| `/lang help` | `/iglanguages` | Shows the help menu. | None |
| `/lang set <lang>` | | Sets your personal language. | None |
| `/lang list` | | Lists installed languages. | None |
| `/lang auto` | | Auto-detects your language. | None |
| `/lang get [player]` | | Checks a player's current language. | `iglanguages.admin` |
| `/lang reload` | | Reloads config and language files. | `iglanguages.admin` |

> **Note:** The main permssion `iglanguages.admin` grants access to all administrative commands.

---

## 🎨 Formatting & Colors

IGLanguages makes your messages look great!

### Standard Colors
Use the classic Minecraft color codes:
- `&a` for Green
- `&c` for Red
- `&l` for **Bold**

### Hex Colors
Use specific hex codes for precise colors:
- `&{#FF0000}` gives you bright red.

### MiniMessage (Modern Formatting)
If you are on a modern version (1.16+ Paper), you can use **MiniMessage** for gradients and more!
- **Rainbow:** `<rainbow>This is a rainbow text</rainbow>`
- **Gradient:** `<gradient:blue:red>This fades from blue to red</gradient>`
- **Clickable:** `<click:run_command:/say hello>Click me!</click>`

---

## 📁 File Organization & Best Practices (Important!)

**Recommendation:** Use **multi-folders** to organize your language files!

-   **Root Files (Legacy/Simple):**
    Files directly inside the language folder (e.g., `langs/pt_br/messages.yml`) do **NOT** use the filename as a prefix.
    -   Key `welcome` in `messages.yml` -> `%lang_welcome%`
    -   ⚠️ **Warning:** If two root files have the same key `welcome`, they will conflict!

-   **Multi-Folders (Recommended):**
    Files inside settings/folders use the folder and filename as a prefix. This prevents conflicts and keeps things organized.
    -   File: `langs/pt_br/menus/main.yml`
    -   Key: `title`
    -   Placeholder: `%lang_menus.main_title%` (Format: `folder.filename_key`)

---

## 💡 Examples for Server Owners

Here are some practical ways to use **IGLanguages** on your server!

### 1. Multilingual Welcome Message (Root File)
Make your players feel at home by welcoming them in their own language.

**Step 1: Define messages**
In `langs/en_us/messages.yml`:
```yaml
welcome: "&eWelcome &f%player_name% &eto the server!"
```
In `langs/pt_br/messages.yml`:
```yaml
welcome: "&eBem-vindo &f%player_name% &eao servidor!"
```

**Step 2: Use the placeholder**
Since these are in the root folder, use the key directly:
- `%lang_welcome%`

### 2. Translating Scoreboards (Organized Folder)
Make your scoreboard multilingual using PlaceholderAPI!

**In `langs/en_us/systems/board.yml`:**
```yaml
title: "&bMy Server"
money: "Money"
```
**In `langs/pt_br/systems/board.yml`:**
```yaml
title: "&aMeu Servidor"
money: "Dinheiro"
```

**In your Scoreboard Config:**
Use the `folder.filename_key` namespace:
```yaml
Title: "%lang_systems.board_title%"
Lines:
  - "%lang_systems.board_money%: %vault_eco_balance%"
```

### 3. Localization for Menus
If you use DeluxeMenus, you can create fully translated GUIs.

**In `langs/en_us/menus/main.yml`:**
```yaml
title: "Server Menu"
shop: "Shop"
```

**In `DeluxeMenus/config.yml`:**
```yaml
gui_menus:
  main_menu:
    menu_title: "%lang_menus.main_title%"
    items:
      'shop':
         display_name: "%lang_menus.main_shop%"
```

### 4. Parameterized Placeholders (Dynamic Arguments)

Pass dynamic values directly into your translations using `{0}`, `{1}`, etc. This lets you reuse the same translation template with different arguments — no need to create a separate key for every variant!

**Syntax:** `%lang_<key>:<arg0>,<arg1>,...%`

**In `langs/en_us/menus/lobby.yml`:**
```yaml
server_name: "⚑ Lobby {0}"
server_lore:
  - " ● Connected: {0}"
  - " ● Max Capacity: {1}"
```

**Usage in any plugin config (DeluxeMenus, scoreboard, etc.):**
```yaml
display_name: "%lang_menus.lobby_server_name:#01%"
lore:
  - "%lang_menus.lobby_server_lore:{server_online},{server_max_players}%"
```

**Result:**
```
⚑ Lobby #01
 ● Connected: 42
 ● Max Capacity: 100
```

#### How it works
| Feature | Syntax | Example |
| :--- | :--- | :--- |
| Simple arg | `{0}`, `{1}`, ... | `%lang_key:value%` → replaces `{0}` with `value` |
| Multiple args | Comma-separated | `%lang_key:a,b,c%` → `{0}`=a, `{1}`=b, `{2}`=c |
| PAPI in args | Bracket placeholders | `%lang_key:{player_name},{server_online}%` → resolved automatically |
| Literal comma | Escape with `\,` | `%lang_key:hello\, world%` → arg = `hello, world` |
| Missing arg | Left as-is | `{2}` with only 2 args stays as `{2}` |
| No args | Works as before | `%lang_key%` → fully backward compatible |

> **Tip:** Arguments also work inside nested `%lang_*%` placeholders! If a translation contains `%lang_other_key:arg%`, the inner placeholder is resolved with its own arguments.

---

## 🔌 For Developers (API)

Want to hook into IGLanguages? Here is how to use our API.

### 1. Add Repository & Dependency
#### Maven
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependency>
    <groupId>com.github.IceGames23</groupId>
    <artifactId>IGLanguages</artifactId>
    <version>{LATEST_VERSION}</version>
    <scope>provided</scope>
</dependency>
```

#### Gradle
```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.IceGames23:IGLanguages:{LATEST_VERSION}'
}
```

### 2. Access variables via PlaceholderAPI
Use these placeholders in your own plugin or config:
- `%lang_player%` - Returns the player's current language code (e.g., `en_us`).
- `%lang_keys_path%` - Returns a translated string from the language file.
  - *Example:* `%lang_messages.prefix%` gets the `prefix` key from `messages.yml`.

### 3. Java API Usage
```java
import me.icegames.iglanguages.IGLanguages;
import me.icegames.iglanguages.api.IGLanguagesAPI;

public void onEnable() {
    if (Bukkit.getPluginManager().isPluginEnabled("IGLanguages")) {
        IGLanguagesAPI api = IGLanguages.getInstance().getAPI();

        // Get a translation for a player
        String message = api.getPlayerTranslation(player, "messages.welcome");
        player.sendMessage(message);

        // Get a translation with arguments ({0}, {1}, ...)
        String lobby = api.getPlayerTranslation(player, "menus.lobby_server_name", "#01");
        String lore = api.getPlayerTranslation(player, "menus.lobby_server_lore", "42", "100");

        // Get translation by language code with arguments
        String msg = api.getLangTranslation("en_us", "menus.lobby_server_name", "Arena");

        // Get default language
        String defaultLang = api.getDefaultLang();

        // Check if language exists
        if(api.hasLanguage("pt_br")) {
             // ...
        }

        // Reload the plugin
        api.reload();
    }
}
```

### Available API Methods

| Method | Description |
| :--- | :--- |
| [getPlayerLang(Player)](file:///c:/Users/icega/IdeaProjects/IGLanguages/src/main/java/me/icegames/iglanguages/api/IGLanguagesAPI.java#38-47) | Gets the player's current language code. |
| [setPlayerLang(Player, String)](file:///c:/Users/icega/IdeaProjects/IGLanguages/src/main/java/me/icegames/iglanguages/manager/LangManager.java#93-110) | Sets and saves a player's language. |
| [getPlayerTranslation(Player, String)](file:///c:/Users/icega/IdeaProjects/IGLanguages/src/main/java/me/icegames/iglanguages/api/IGLanguagesAPI.java#70-80) | Gets a translation using the player's language. |
| getPlayerTranslation(Player, String, String...) | Gets a translation with parameterized arguments (`{0}`, `{1}`, ...). |
| [getLangTranslation(String, String)](file:///c:/Users/icega/IdeaProjects/IGLanguages/src/main/java/me/icegames/iglanguages/api/IGLanguagesAPI.java#59-69) | Gets a translation for a specific language code. |
| getLangTranslation(String, String, String...) | Gets a translation for a language with parameterized arguments. |
| [getAvailableLangs()](file:///c:/Users/icega/IdeaProjects/IGLanguages/src/main/java/me/icegames/iglanguages/api/IGLanguagesAPI.java#81-89) | Returns a list of all loaded language codes. |
| [getDefaultLang()](file:///c:/Users/icega/IdeaProjects/IGLanguages/src/main/java/me/icegames/iglanguages/api/IGLanguagesAPI.java#143-151) | Returns the server's default language. |
| [hasLanguage(String)](file:///c:/Users/icega/IdeaProjects/IGLanguages/src/main/java/me/icegames/iglanguages/api/IGLanguagesAPI.java#152-162) | Checks if a language code is loaded. |
| [reload()](file:///c:/Users/icega/IdeaProjects/IGLanguages/src/main/java/me/icegames/iglanguages/manager/LangManager.java#167-173) | Reloads the plugin configuration and languages. |
