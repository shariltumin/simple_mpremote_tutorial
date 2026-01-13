# mpremote Usage Examples

Here are some practical examples of how to use `mpremote` in your daily workflow.

## 1. Quick Device Check

Check what's on your device and what version it is running.

```bash
mpremote ls
mpremote eval "import sys; print(sys.implementation)"
```

## 2. Development Workflow

Iterate on a script named `main.py` without copying it to the device every time.

```bash
# Edit main.py locally, then run it on the device instantly
mpremote run main.py
```

## 3. Deployment

Once you are happy with your code, copy it to the device.

```bash
# Copy main.py and other modules
mpremote cp main.py :main.py
mpremote cp my_module.py :my_module.py
# Soft reset to start the new code
mpremote soft-reset
```

## 4. Cleaning Up

Remove specific files or clear a directory.

```bash
mpremote rm old_test.py
mpremote rmdir temp_logs
```

## 5. Installing Dependencies

If your project requires a library from `micropython-lib`.

```bash
# Install 'requests' library
mpremote mip install requests
```

## 6. Testing Hardware

Interact with hardware directly from the command line.

```bash
# Toggle an LED (assuming it's on Pin 2)
mpremote exec "from machine import Pin; p = Pin(2, Pin.OUT); p.value(1)"
```

## 7. Working with Multiple Devices

If you have two devices connected (e.g., `ttyACM0` and `ttyACM1`).

```bash
# List files on the first device
mpremote a0 ls

# Run a test script on the second device
mpremote a1 run test_sensor.py
```

## 8. Continuous Testing using Mount

Mount your source directory and run tests from the device that import your local code.

```bash
# Mount current dir and run the test suite
mpremote mount . exec "import tests; tests.run()"
```

### 8.1. Why use `mpremote mount .`

✦ Using mpremote mount . saves the flash life of your development board because it bypasses writing to
  the device's internal storage during your coding and testing loop.

  Here is the breakdown of why this matters:

   1. Flash Memory Wear: The flash memory on microcontrollers (like ESP32, RP2040, Pyboard) has a
      limited number of write cycles (typically 10,000 to 100,000). Every time you save or copy a file
      to the board, you use up some of this lifespan.
   2. The "Copy" Workflow: In a traditional workflow, you edit code on your computer, copy it to the
      board (a write operation), and then run it. If you do this hundreds of times a day while
      debugging, you are constantly wearing down the specific sectors of flash memory where your code
      lives.
   3. The "Mount" Workflow: When you use mpremote mount ., your computer's folder becomes a "virtual"
      drive for the microcontroller. When the board needs to run your code, it reads it directly from
      your computer over the USB cable.
       * No data is written to the board's flash.
       * The board runs the code directly from its RAM (after reading it from your PC).

  Summary: You effectively shift the heavy read/write load to your computer's robust SSD/HDD and RAM,
  only writing to the microcontroller's flash once—at the very end when your project is finished and
  ready to be deployed.


## 9. RTC

```bash
$ mpremote rtc
(2015, 1, 1, 4, 0, 0, 0, 0)
$ mpremote rtc --set
$ mpremote rtc
(2026, 1, 13, 1, 11, 22, 4, 457031)

```

## 10. Compile, Load, Execute

```bash
$ mpc -O3 test_tasks_2e.py; mpr a0 cp test_tasks_2e.mpy :test.mpy; mpr a0 exec "import test"
```

I use mpremote often so I prefer a shorter name.

```bash
sharil@kaki5:~$ which mpr
/home/sharil/bin/mpr
sharil@kaki5:~$ ls -l /home/sharil/bin/mpr
lrwxrwxrwx 1 sharil sharil 11 Nov 18 20:12 /home/sharil/bin/mpr -> mpremote.py
```

The `mpr` is a soft link to `mpremote.py`.

The `mpc` a script the call `mpy-cross`. The script follows:

```bash
#!/bin/bash

# Function to print usage message
function usage() {
  echo "Usage: ./com [-D dir] -a architecture [-O optimization] files..."
  echo "  -D (optional) Subdirectory to store compiled files (default: current)"
  echo "  -a (optional) MCU architecture for native emitter"
  echo "    e.g., x86, x64, armv6, armv6m, armv7m, armv7em, armv7emsp, armv7emdp, "
  echo "          xtensa, xtensawin)"
  echo "  -O (optional) Optimization level (e.g., -O0, -O2, -Os)"
  echo "  files: List of Python files to compile"
  exit 1
}

# Default values
dir="."
optimization="0"

# Parse options and arguments
while getopts ":D:a:O:" opt; do
  case $opt in
    D) dir="$OPTARG";;
    a) architecture="$OPTARG";;
    O) optimization="$OPTARG";;
    \?) usage;;
  esac
done

# Shift arguments to skip processed options
shift $((OPTIND-1))

# Check if required arguments are present
#if [[ -z "$architecture" ]]; then
#  echo "Error: Please provide an MCU architecture using the -a option."
#  exit 1
#fi

# Check if files are provided
if [[ $# -eq 0 ]]; then
  echo "Error: Please provide Python files to compile."
  exit 1
fi

# Loop through each file argument
for file in "$@"
do
  # Check if the file exists
  if [[ ! -f "$file" ]]; then
    echo "Error: File '$file' does not exist."
    continue
  fi

  # Get the base filename without the extension
  base_name="${file%.*}"

  # Construct output filename and path
  output_file="$dir/$base_name.mpy"

  # Build mpy-cross command
  mpy_cmd="mpy-cross -o $output_file"

  # Add optional optimization flag
  if [[ -n "$optimization" ]]; then
    mpy_cmd+=" -O$optimization"
  fi

  # Add architecture flag
  if [[ -n "$architecture" ]]; then
    mpy_cmd+=" -march=$architecture -X emit=native"
  fi

  # Add source file argument
  mpy_cmd+=" $file"

  # Execute the mpy-cross command and handle errors
  if ! $mpy_cmd; then
    echo "Error: Compilation of '$file' failed."
    echo "$mpy_cmd"
    exit 1
  fi

  echo "Compiled '$file' to '$output_file'"
done

```

This process will load the compiled file `test_tasks_2e.mpy` to the board as `test.mpy`

```bash
$ mpr ls
ls :
         301 boot.py
          34 main.py
        2597 pybcdc.inf
         526 README.txt
         911 test.mpy
```

Why we need to do that? Because:
```bash
$ mpr run test_tasks_2e.mpy
Traceback (most recent call last):
  File "<stdin>", line 1
SyntaxError: invalid syntax
```

Running a compiled **mpy** file is not supported (yet).


## 11. AI agent

Now it's time to teach your AI agent how to use `mpremote`. Assign it a task and enjoy a cup of coffee while you wait.

