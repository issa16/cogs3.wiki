### Import daily compute

```
nohup python3 manage.py import_historical_daily_compute \
    --input_dir /home/projects/src/cogs3/historical_data/daily_compute/ >> historical_daily_compute.log &
```

### Import daily compute LIGO

```
nohup python3 manage.py import_historical_daily_compute_ligo \
    --input_dir /home/projects/src/cogs3/historical_data/daily_compute_ligo/ >> historical_daily_compute_ligo.log &
```

### Import user last login

```
nohup python3 manage.py import_historical_user_last_login \
    --input_dir /home/projects/src/cogs3/historical_data/user_last_login/ >> historical_user_last_login.log &
```
### Import weekly storage

```
nohup python3 manage.py import_historical_weekly_storage \
    --input_dir /home/projects/src/cogs3/historical_data/weekly_storage/ >> historical_weekly_storage.log &
```