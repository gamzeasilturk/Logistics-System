# Logistics System

![React](https://img.shields.io/badge/React-23478A?style=flat) ![Python](https://img.shields.io/badge/Python-23478A?style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-23478A?style=flat)

A web application for coordinating trips, drivers and vehicles. Operations staff can manage trip records and review activity from a dashboard.

> **Register driver and vehicle → Create trip → Update record → Review dashboard**

## Recovering from mistakes

Deleting a trip moves it into a separate list. An authorized user can restore the record without re-entering the trip details.

| Area | Responsibility |
| --- | --- |
| React interface | Trip forms, record lists and dashboard views |
| Python API | Driver, vehicle and trip operations |
| Administration | Role checks, activity history and record recovery |

---

[Gamze Asiltürk · Portfolio](https://github.com/gamzeasilturk) · This repository contains project documentation only. The source code is private.
