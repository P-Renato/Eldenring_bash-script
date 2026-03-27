# Elden Ring Class Selector & Battle Simulator

A fun, interactive Bash script that simulates character class selection and turn-based combat encounters inspired by Elden Ring.

## Description

This script provides a lightweight RPG-style experience in the terminal. Players choose from three character classes, each with unique stats, then engage in two random battle encounters. The script demonstrates fundamental Bash programming concepts including:

- User input handling
- Conditional statements (if/case)
- Random number generation
- Environment variable checking
- Exit codes

## Features

- **Class Selection System**: Choose from three distinct classes:
  - **Samurai**: Balanced fighter with 10 HP and 20 attack
  - **Prisoner**: Moderate HP (20) but lower attack (4)
  - **Prophet**: High HP (30) but lower attack (4)

- **Interactive Dialogue**: Respond to prompts that affect gameplay flow

- **Two Battle Encounters**:
  - **First Beast**: 50/50 chance battle requiring a correct guess (0-1)
  - **Second Beast**: More challenging 10% chance encounter (1-10), with a special cheat code option

- **Special Features**:
  - Hidden cheat code ("alight") for the second battle
  - Developer mode for user "dci-student" (automatic victory)

## Requirements

- Bash shell (Linux, macOS, or WSL on Windows)
- Terminal with standard input/output capabilities

## Installation

1. Download the script to your local machine:
```bash
curl -O https://your-repo-url/elden-ring-battle.sh
# or manually create the file with the script contents


## Credits & Attribution

This script was built by following **NetworkChuck's** YouTube tutorial on Bash scripting. NetworkChuck is a popular tech educator who creates engaging content on cybersecurity, Linux, and IT certifications.

**Original Tutorial**: [Link to NetworkChuck's Bash Scripting Tutorial]

This script is part of a learning exercise demonstrating:
- Bash scripting fundamentals
- Interactive terminal applications
- Random number generation in Bash
- Conditional logic and user input handling

**NetworkChuck's Channel**: [https://www.youtube.com/@NetworkChuck](https://www.youtube.com/@NetworkChuck)

**Disclaimer**: This script was created for educational purposes while following along with the tutorial. All credit for the original concept and teaching goes to NetworkChuck.
