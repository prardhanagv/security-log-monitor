
# SOC Log Analysis using Python

This project demonstrates basic Security Operations Center (SOC) log analysis
by detecting failed login attempts from authentication logs and identifying
potential brute-force attacks.

## Project Overview
The script parses authentication log files, counts failed login attempts per
IP address, and raises alerts when suspicious thresholds are exceeded.

## Why this matters
Log analysis is a core responsibility of SOC Level 1 analysts. This project
simulates real-world alert detection and basic security automation using Python.

## Features
- Reads authentication logs
- Identifies failed login attempts
- Detects possible brute-force attacks
- Generates basic security alerts

## Attack Scenario Covered
- Brute-force login attempts
- Credential abuse

## Folder Structure
