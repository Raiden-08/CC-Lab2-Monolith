# Lab 2: Monolithic Architecture - Optimizations

This repository contains the code for the Monolithic Architecture Lab, including the fixes and performance optimizations.

## 1. Checkout Optimization
- **File:** `checkout/__init__.py`
- **Change:** Replaced the inefficient `while fee > 0` loop with a direct summation of event fees to fix the high response time.

## 2. Events Route Optimization
- **File:** `main.py` (inside the `events` function)
- **Change:** Removed the `waste` loop that was performing 3,000,000 unnecessary calculations per request.

## 3. My-Events Route Optimization
- **File:** `main.py` (inside the `my_events` function)
- **Change:** Removed the `dummy` loop that iterated 1,500,000 times to simulate artificial latency.
