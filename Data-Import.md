### Find date range of LIGO file

```
nohup python3 manage.py find_date_range_of_ligo_file \
   --file ligo_merge_03_2021_alternative.out >> find_date_range_of_ligo_file.log
```

### Import LIGO daily compute stats

```
nohup python3 manage.py import_daily_compute_ligo \
  --file ligo_merge_03_2021_alternative.out >> daily_compute_ligo_output.log
```

### Import daily compute stats

```
nohup python3 manage.py import_daily_compute \
   --file hawk_10_2021.out \
   -d 01 \
   -m 10 \
   -y 2020 \
   -s CF >> daily_compute_output.log
```

### Import user last login stats

```
nohup python3 manage.py import_user_last_login \
   --file lastlogs_20200528.csv >> user_last_login_output.log
```

### Import weekly storage stats

```
nohup python3 manage.py import_weekly_storage \
   --homefile project_usage_home_all_20200516.csv \
   --scratchfile project_usage_scratch_all_20200516.csv \
   -d 16 \
   -m 05 \
   -y 2020 \
   -s CF >> weekly_storage_output.log
```