To use Mousehook simply download it from releases and run it with any of the [supported games](https://github.com/marinesciencedude/xenia-canary-mousehook?tab=readme-ov-file#supported-games)

# Mousehook
within `xenia-canary-mousehook.config.toml` or `xenia-canary-mousehook-netplay.config.toml` 

exists a [MouseHook] section, this goes over some of the options.

***

## sensitivity
Changes Mouse sensitivity in games as in-game option is ignored, supports non-decimal numbers i.e `1.25`

```toml
sensitivity = 1.25
```

## fov_sensitivity
Changes Mouse sensitivity when FOV decreases, 1.0 will still scale with the FOV. 

Only applied for Call Of Duty, Dead Rising, Red Dead Redemption & Unreal Engine 3 Games
```toml
fov_sensitivity = 0.9
```

## right_stick_hold_time_workaround

How long right stick should be held for when mouse is moved in a direction for games that use this workaround, default is `33` and shouldn't be changed unless required.
```toml
right_stick_hold_time_workaround = 33
```

## ue3_use_timer_to_hook_workaround
Mousehook hooks/injects into UE3 games after intro finished playing to avoid crashing, the check for intro playing might be unreliable try setting this value above 10 if crashing occurs.
```toml
ue3_use_timer_to_hook_workaround = 15
```

# Bindings

Although Mousehook injects mouse into games, it does not implement native keyboard support and relies on emulating the controller for movement/actions.

this comes in a form of a `bindings.ini` file.

This [first block](https://github.com/user-attachments/assets/2358a7cb-2e59-4a11-bd3a-13c0859fd7f6) are controls meant for games not handled by Mousehook/not included in the ini file.

For per-game bindings the format is.

```toml
[TitleID Mode - Game Name]
```
for example
```toml
[5454082B Default - Red Dead Redemption]
```

Bindings for each game is determined by the TitleID not the Game name.

Mode is usually default unless Mousehook has implemented context-specific bindings for it.
Games with context-specific bindings.

Red Dead Redemption: `Default` - `Horse`

GoldenEye XBLA: `Default` - `Watch`

Saints Row 2: `Default` - `WheelOpen` - `Menu` - `Vehicle` - `Helicopter` - `Aircraft`
