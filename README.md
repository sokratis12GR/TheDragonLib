# TheDragonLib (TDL)

[![CurseForge downloads](http://cf.way2muchnoise.eu/full_thedragonlib_downloads.svg)](https://www.curseforge.com/minecraft/mc-mods/thedragonlib)
[![Supported versions](http://cf.way2muchnoise.eu/versions/thedragonlib.svg)](https://www.curseforge.com/minecraft/mc-mods/thedragonlib/files/all)
[![License](https://img.shields.io/github/license/sokratis12GR/TheDragonLib.svg)](./LICENSE)

**[Download](https://www.curseforge.com/minecraft/mc-mods/thedragonlib/files)** · **[Issues](https://github.com/sokratis12GR/TheDragonLib/issues)**

## About

TheDragonLib is a **configuration toolkit** for **NeoForge** mods, created and maintained by **[sokratis12GR | SoFoDev](https://sokratis.space)**. It takes the work out of defining, registering and editing mod configs, and turns plain text config lists into proper in-game editors with searchable pickers, validated multi-field rules and copy/paste between lists.

It powers the config screens of (most of) SoFoDev's mods, such as **[ArmorPlus](https://www.curseforge.com/minecraft/mc-mods/armorplus)**, **[Sword-Displays](https://www.curseforge.com/minecraft/mc-mods/sword-displays)** and **[Mob-Settings](https://www.curseforge.com/minecraft/mc-mods/mob-settings/)**.

## Configuration features

### Defining and registering configs
- **One-call `ModConfigSpec` setup** (`ConfigHelper`/`ConfigHolder`) - build and register a spec without repeating NeoForge's builder/register boilerplate in every mod.
- **Config screen wiring** (`ConfigScreenHelper`) - hook up NeoForge's built-in `ConfigurationScreen`, or swap in custom screens for individual list keys.

### Picking entries instead of typing ids
- **Searchable entry picker** (`EntryPickerScreen`) - filter by category and search, select one or many entries at once.
- **Registry-backed candidates** (`RegistryCandidates`) - items, entities, biomes, enchantments and more, with a fallback for datapack registries when no world is loaded.
- **Pick-or-type list screen** (`PickerListScreen`) - a drop-in replacement for a config list that adds a picker button next to manual entry.

### Rule editor for multi-field config lists
For lists where each line holds several values (e.g. `"entry_id|other_id|1|0.05"`), `RuleType`/`RuleListScreen`/`RuleEditScreen` give you a full editor:
- **Validated fields** - pickers, numbers, chances and toggles, each checked as you type.
- **Flexible layout** - a scrolling form, fields sharing a row, icon toggles and grey placeholders for empty optional values.
- **Copy and paste** - move lines between lists, paste straight from the `.toml` file, and convert lines between different rule lists field by field.
- **Grouping** - collapse lines that share a value into a single row.
- **Extra data after ids** (`FieldExtension`) - edit item components or entity NBT in their own screen.
- **Tags and whole mods** (`RuleSuggestionSource.selectors`) - values like `#minecraft:logs` or `modid:*`.
- **Unsaved-changes prompt** - Save, Discard or Keep editing when leaving with changes.

### Other utilities
- **Roman numerals** (`RomanNumeralUtil`).
- **Client rendering helpers** (`PoseStackHelper`, `RenderingUtils`, `GLStateHelper`, `ClientUtills`) - `PoseStack` transforms and limb-swing animation math for block entity/model renderers.

## For Players

TheDragonLib doesn't add any content of its own - install it because another mod (e.g. ArmorPlus) lists it as a required dependency. What you'll notice is the config screens of those mods: pickers instead of typing ids by hand, and editors that check your values before saving.

## For Modders

See [Adding TheDragonLib to your mod](#adding-thedragonlib-to-your-mod) and the [Configuration guide](#configuration-guide) below.

## Download

### [Get the latest version from CurseForge](https://www.curseforge.com/minecraft/mc-mods/thedragonlib/files)

See all supported Minecraft versions on the **[CurseForge files page](https://www.curseforge.com/minecraft/mc-mods/thedragonlib/files/all)**.

## Community

Bug reports and feature requests go on the **[issue tracker](https://github.com/sokratis12GR/TheDragonLib/issues)**.

## Adding TheDragonLib to your mod

Add CurseMaven and depend on TheDragonLib's file id (check the [files page](https://www.curseforge.com/minecraft/mc-mods/thedragonlib/files) for the latest id):

```groovy
repositories {
    maven { url = 'https://cursemaven.com'; content { includeGroup 'curse.maven' } }
}

dependencies {
    implementation "curse.maven:thedragonlib-248055:<fileId>"
}
```

And declare the dependency in `neoforge.mods.toml`:

```toml
[[dependencies.yourmodid]]
    modId = "thedragonlib"
    type = "required"
    versionRange = "[1.5.0,)"
    ordering = "NONE"
    side = "BOTH"
```

## Configuration guide

### Building and registering a `ModConfigSpec`

`ConfigHelper`/`ConfigHolder` wrap the usual `ModConfigSpec.Builder().configure(...)` boilerplate:

```java
public class MyConfig {
    public static final ConfigHolder<MyConfig> HOLDER = ConfigHelper.build(MyConfig::new);

    public final ModConfigSpec.IntValue someNumber;
    public final ModConfigSpec.ConfigValue<List<? extends String>> someList;

    public MyConfig(ModConfigSpec.Builder builder) {
        someNumber = builder.comment("Some number").defineInRange("someNumber", 10, 0, 100);
        someList = builder.comment("Some ids").defineList("someList", List.of(), () -> "", o -> true);
    }
}

// in your mod constructor:
MyConfig.HOLDER.register(modContainer, ModConfig.Type.COMMON);
// or in one call:
ConfigHolder<MyConfig> holder = ConfigHelper.buildAndRegister(modContainer, ModConfig.Type.COMMON, MyConfig::new);
```

### Wiring NeoForge's built-in `ConfigurationScreen`

If none of your config lists need a picker button, this is all you need:

```java
ConfigScreenHelper.registerDefaultScreen(modContainer);
```

If a list should offer a searchable picker (ids from a registry, entities, etc.) instead of manual
text entry, register a custom section screen and swap in a `PickerListScreen` for that one key:

```java
ConfigScreenHelper.registerSectionScreen(modContainer, (configScreen, type, modConfig, title) ->
        new ConfigurationScreen.ConfigurationSectionScreen(configScreen, type, modConfig, title) {
            @Override
            protected <T> ConfigurationListScreen<T> createList(String key, Component title,
                    ModConfigSpec.ListValueSpec spec, ModConfigSpec.ConfigValue<List<T>> valueList) {
                if (!key.equals("someList")) return super.createList(key, title, spec, valueList);
                return (ConfigurationListScreen<T>) new PickerListScreen<>(this, key, title, spec,
                        (ModConfigSpec.ConfigValue<List<String>>) (Object) valueList,
                        myEntryPicker, Component.literal("Pick"),
                        Component.literal("No world loaded"), Component.literal("Add manually"));
            }
        });
```

### Picking entries from a registry (`RegistryCandidates` + `EntryPickerScreen`)

`RegistryCandidates` turns a built-in or datapack registry into a searchable `Candidate` list,
including a title-screen fallback for datapack registries (biomes, enchantments) when no world is
loaded. Combine it with `EntryPickerScreen` via your own `EntryPicker`:

```java
public class ItemPicker implements EntryPicker {
    @Override
    public boolean isAvailable() {
        return true;
    }

    @Override
    public void open(Screen parent, List<?> current, Consumer<List<String>> add) {
        List<EntryPickerScreen.Candidate> candidates = RegistryCandidates.of(RegistryCandidates.Source.ITEM);
        List<EntryPickerScreen.Category> categories = List.of(
                new EntryPickerScreen.Category(Component.literal("All"), c -> true));
        Set<String> existing = current.stream().map(String::valueOf).collect(Collectors.toSet());
        EntryPickerScreen.Labels labels = new EntryPickerScreen.Labels(
                Component.literal("Category"), Component.literal("Search"), Component.literal("Select all"),
                n -> Component.literal("Add " + n), id -> Component.literal("Already added"));

        Minecraft.getInstance().setScreen(new EntryPickerScreen(Component.literal("Pick an item"),
                parent, candidates, categories, existing, false, labels, add));
    }
}
```

### A heavier, multi-field config list (`RuleType`/`RuleListScreen`)

For pipe-delimited rows with several validated fields (e.g. `"entry_id|other_id|1|0.05"`), edited in
place rather than appended-and-forgotten, implement `RuleSuggestionSource` for your id lookups and
describe the row layout with `RuleType`:

```java
RuleType myRule = new RuleType("myRule", List.of(
        RuleType.picker("entity", RuleType.Kind.ENTITY, false),
        RuleType.picker("item", RuleType.Kind.ITEM, false),
        RuleType.integer("amount", 1, 64),
        RuleType.chance(true)
), -1, -1);

RuleListContext ctx = new RuleListContext("mymod.ui.", "mymod.configuration.", mySuggestionSource);

Minecraft.getInstance().setScreen(new RuleListScreen(parent, myRule, ctx, currentRules,
        updatedRules -> myConfig.someList.set(updatedRules)));
```

The editor is a scrolling form, so any number of fields stays reachable. Fields can share a row, and an
empty optional value can say what it stands for:

```java
RuleType.picker("catalyst", RuleType.Kind.ITEM, false).asOptional(),
RuleType.integer("count", 1, 64).asOptional().asInline().withFallback("1") // next to the catalyst, shows a grey 1 while empty
```

Inline fields get their own row again on narrow screens. Number inputs and buttons are only as wide as
their largest value, and pickers share what's left of the row. Toggles can be small icon buttons on a
row with one label, using the `field.<name>` translation given to `withRowLabel`:

```java
RuleType.toggle("head").withIcon(InventoryMenu.EMPTY_ARMOR_SLOT_HELMET).withRowLabel("pieces"),
RuleType.toggle("chest").withIcon(InventoryMenu.EMPTY_ARMOR_SLOT_CHESTPLATE).asInline()
```

Toggles can also save values other than `true`/`false`. Made optional with the off value as its fallback,
the value is left out of the line while it's off:

```java
RuleType.toggle("mode").withToggleValues("strict", "loose")
```

#### Copy, paste and grouping

Copy all and Paste move lines between lists. Copied text starts with a `# <mod>:<key>` header, and Paste
also accepts lines copied straight from the `.toml` file. With `withConversions`, lines copied from your
other rule lists are converted field by field (matched by name). `withGrouping` collapses lines that share
a value in one field into a single row that opens just those lines:

```java
new RuleListScreen(parent, myRule, ctx, currentRules, updatedRules -> myConfig.someList.set(updatedRules))
        .withConversions(key -> myRuleTypesByKey.get(key)) // null for keys that aren't rule lists
        .withGrouping(0, 3); // group by field 0 once a value has 3 or more lines
```

Leaving a rule list or the rule editor with changes asks to Save, Discard or Keep editing. Done still saves
straight away.

#### Extra data after an id (`FieldExtension`)

For picker values that carry data after their id (e.g. `minecraft:diamond_sword[damage=5]` or
`minecraft:zombie{IsBaby:1b}`), implement `FieldExtension` and pass it to `RuleListContext`. The field
gets a button that opens your data editor. Suggestions, validation and names use only the id part:

```java
RuleListContext ctx = new RuleListContext("mymod.ui.", "mymod.configuration.", mySuggestionSource, myItemDataExtension);
```

#### Tags and whole mods (`RuleSuggestionSource.selectors`)

Override `selectors(field)` in your `RuleSuggestionSource` to offer values that stand for several entries,
like tags (`#minecraft:logs`) or a whole mod (`modid:*`). They're listed after `*` for fields that accept
wildcards and rejected by fields that don't.

#### Translations

Your translations need the `ui` keys `copy`, `paste`, `copied` and `pasted` for the buttons that copy an
entry as text and paste it back. The newer keys (`copyAll`, `pasteLines.*`, `copiedAll`, `group.*` and
`unsaved.*`) have English fallbacks, so you only need to add them if you want to translate them.

## Other utilities

### Roman numerals

```java
String tier = RomanNumeralUtil.generate(4); // "IV"
```

### Client rendering helpers

```java
// Drawing an ItemStack inside a block entity renderer:
PoseStackHelper.translateAndScale(poseStack, new Vec3(0.5, 0.8, 0.5), new Vec3(0.5, 0.5, 0.5));
PoseStackHelper.rotateItem(poseStack, 0, rotationDegrees, 0);

// Limb-swing animation math for a ModelPart:
RenderingUtils.swing(rightArm, 1.0f, 1.0f, 0.0f, 0.0f, limbSwing, limbSwingAmount);
```

## Repository

[![GitHub stars](https://img.shields.io/github/stars/sokratis12gr/thedragonlib.svg?style=social&label=Stars)](https://github.com/sokratis12GR/TheDragonLib/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/sokratis12gr/thedragonlib.svg?style=social&label=Fork)](https://github.com/sokratis12GR/TheDragonLib/fork)
[![GitHub watchers](https://img.shields.io/github/watchers/sokratis12gr/thedragonlib.svg?style=social&label=Watch)](https://github.com/sokratis12GR/TheDragonLib/watchers)

[![Open issues](https://img.shields.io/github/issues/sokratis12gr/thedragonlib.svg?colorB=green)](https://github.com/sokratis12GR/TheDragonLib/issues)
[![Closed issues](https://img.shields.io/github/issues-closed/sokratis12gr/thedragonlib.svg?colorB=ff5900)](https://github.com/sokratis12GR/TheDragonLib/issues?q=is%3Aissue+is%3Aclosed)
[![Open pull requests](https://img.shields.io/github/issues-pr/sokratis12gr/thedragonlib.svg?colorB=green)](https://github.com/sokratis12GR/TheDragonLib/pulls)
[![Closed pull requests](https://img.shields.io/github/issues-pr-closed/sokratis12gr/thedragonlib.svg?colorB=ff5900)](https://github.com/sokratis12GR/TheDragonLib/pulls?q=is%3Apr+is%3Aclosed)
[![Contributors](https://img.shields.io/github/contributors/sokratis12gr/thedragonlib.svg)](https://github.com/sokratis12GR/TheDragonLib/graphs/contributors)
[![Commit activity](https://img.shields.io/github/commit-activity/m/sokratis12gr/thedragonlib.svg)](https://github.com/sokratis12GR/TheDragonLib/commits)

## License

TheDragonLib is licensed under the LGPLv3 license. Full license is in [LICENSE](./LICENSE).
