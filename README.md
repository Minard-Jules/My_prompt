# Custom Bash Prompt

An advanced and highly configurable bash prompt with memory, CPU, temperature, Git, Conda display and more.

---

## Preview

![](img/Debian.png)

---

## File Structure

```
~/.bash_prompt     ← main prompt script
~/.color           ← ANSI color definitions
```

### Installation

```bash
git clone https://github.com/Minard-Jules/My_prompt.git
mv My_prompt/.bash_prompt ~/
mv My_prompt/.color ~/
rm -rf My_prompt
```

### Activation
Add the following line at the end of `~/.bashrc`:

```bash
if [ -f ~/.bash_prompt ]; then
    . ~/.bash_prompt
fi
```

---

## Configuration

All options are located at the top of the `~/.bash_prompt` file:

```bash
# ── Display ──────────────────────────────────────────────────
__show_memory_usage=true    # Display memory usage
__show_cpu_usage=false      # Display CPU usage
__show_cpu_temp=false       # Display CPU temperature

# ── Memory Unit ──────────────────────────────────────────────
__memory_unit="MiB"         # Display unit (see table)
__memory_unit_fr=true       # Use French units

# ── CPU Smoothing ────────────────────────────────────────────
__cpu_history_size=5        # Moving average window
```

---

## Available Memory Units

### Base 1024 — IEC

| Value | English | French |
|-------|---------|--------|
| `B`   | B       | o      |
| `KiB` | KiB     | Kio    |
| `MiB` | MiB     | Mio    |
| `GiB` | GiB     | Gio    |

### Base 1000 — SI

| Value | English | French |
|-------|---------|--------|
| `KB`  | KB      | Ko     |
| `MB`  | MB      | Mo     |
| `GB`  | GB      | Go     |

### Bits

| Value    | Unit   |
|----------|--------|
| `bits`   | bits   |
| `Kbits`  | Kbits  |
| `Mbits`  | Mbits  |
| `Gbits`  | Gbits  |

> Values read from `/proc/meminfo` are in **KiB** (base 1024), despite the `kB` notation used by the Linux kernel.

---

## Features

### Line 1 — System Information

| Element | Description |
|---------|-------------|
| ` /  / ` | Distribution logo (Debian / Ubuntu / Arch) |
| `user@hostname` | Current user — **red** if root, black otherwise |
| `14:32:05` | Current time |
| ` 3840/7887Mio 48%` | RAM used / total + percentage *(if enabled)* |
| `󰍛 12%` | Moving average CPU load *(if enabled)* |
| `55°C` | CPU temperature *(if enabled)* |
| `󱦟 2.03s` | Last command duration |
| ` master` | Current Git branch *(if in a repository)* |
| `⚙ 2` | Number of background jobs *(if > 0)* |
| `•` / `• (ERROR 1)` | Return code — green if success, red if error |

* distribution

![](img/Debian.png)
![](img/Ubuntu.png)
![](img/Arch.png)

* RAM and CPU

![](img/timer.png)
![](img/Debian.png)
![](img/CPU_usage.png)
![](img/CPU_temp.png)
![](img/CPU_usage_temp.png)

<div style="display: flex; justify-content: space-around; margin: 20px 0;">
    <div>
        <h3 style="text-align: center;">Git</h3>
        <video src="img/git.mp4" width="500" height="500" controls title="Visualization with Blue Orange (divergent) colormap"></video>
    </div>
</div>

https://github.com/user-attachments/assets/84e373c5-34c6-4179-bd05-a31d94c07f03

* Jobs and exit code

![](img/jobs.png)

<div style="display: flex; justify-content: space-around; margin: 20px 0;">
    <div>
        <h3 style="text-align: center;">exit code</h3>
        <video src="img/error.mp4" width="500" height="500" controls title="Visualization with Blue Orange (divergent) colormap"></video>
    </div>
</div>

https://github.com/user-attachments/assets/1d4f8b73-5a24-47d4-836b-f349dafa5ee2

---

### Line 2 — Current Directory

Displays the **path** of the working directory.

![](img/path1.png)
![](img/path2.png)

---

### Line 3 — Environment & Symbol

| Element | Description |
|---------|-------------|
|| No active environment |
| ` base` | Base Conda environment |
| `󱈚 Fortran_env` | Fortran environment |
| ` Python_env` | Python environment |
| ` C_env` | C environment |
| ` Cpp_env` | C++ environment |
| `$` / `#` | User symbol — `$` normal, `#` root |


<div style="display: flex; justify-content: space-around; margin: 20px 0;">
    <div>
        <h3 style="text-align: center;">Conda env</h3>
        <video src="img/conda_env.mp4" width="500" height="500" controls title="Visualization with Blue Orange (divergent) colormap"></video>
    </div>
</div>

https://github.com/user-attachments/assets/a51b4634-bf89-454a-a17c-ca99708fcc37

<div style="display: flex; justify-content: space-around; margin: 20px 0;">
    <div>
        <h3 style="text-align: center;">Root</h3>
        <video src="img/root.mp4" width="500" height="500" controls title="Visualization with Blue Orange (divergent) colormap"></video>
    </div>
</div>

https://github.com/user-attachments/assets/3849c289-20bc-4c6c-af4c-6f439c6c75d9

---

### Execution Time

The execution time of the last command is measured accurately and automatically formatted based on duration:

| Duration | Format | Example |
|----------|--------|---------|
| < 1 second | `ms` | `423ms` |
| < 1 minute | `s` | `12.34s` |
| < 1 hour | `min:sec` | `2m05s` |
| ≥ 1 hour | `h:min:sec` | `1h02m30s` |

---

### Memory Usage

Real-time reading from `/proc/meminfo`:

```
RAM used = MemTotal - MemAvailable
```

> `MemAvailable` is used (not `MemFree`) because it accounts for caches that can be reclaimed by the system.

---

### CPU Load

- Calculated from `/proc/stat` between each prompt display
- **Moving average** over the last `cpu_history_size` readings
- **3% update threshold** to avoid spurious variations
- Early readings won't be displayed until the history is full

---

### CPU Temperature

Read from `/sys/class/thermal/thermal_zone0/temp`. Automatically ignored if the file doesn't exist (virtual machine, etc.).

---

### Git Integration

Displays the current Git branch if the directory is a Git repository. Branch caching in `update_prompt_data` avoids a double `git` call per prompt display.

---

### Conda Environments

Automatic detection of `$CONDA_DEFAULT_ENV` with dedicated icons per environment. Easily extensible for new environments.

---

## Dependencies

| Tool | Usage | Optional |
|------|-------|----------|
| `bash` ≥ 4.0 | Arrays, `(( ))` | No |
| `git` | Current branch | Yes |
| `awk` | Reading `/proc/meminfo` | No |
| `bc` | Decimal calculations (GiB, MB…) | No |
| `conda` | Virtual environments | Yes |
| `Nerd Fonts` | Prompt icons | No |

---

## 🔤 Recommended Font

Icons require a **[Nerd Fonts](https://www.nerdfonts.com/)** font.

Recommended fonts:
- `Cascadia Mono Nerd Font`
- `JetBrainsMono Nerd Font`
- `FiraCode Nerd Font`
- `Hack Nerd Font`
