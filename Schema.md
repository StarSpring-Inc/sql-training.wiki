## activity

Field | Type | Null | Key | Extra
--- | --- | --- | --- | ---
id | int | no | primary | auto_increment
shift_hastus_id | int | no | foreign
name | varchar(100) | no
start_location | varchar(10) | yes
end_location | varchar(10) | yes 
start_time | varchar(10) | no
end_time | varchar(10) | no

## block

Field | Type | Null | Key | Extra
--- | --- | --- | --- | ---
hastus_id | int | no | primary
service_type_id | int | no | foreign
name | varchar(10) | no
start_time | varchar(10) | no
end_time | varchar(10) | no
operating_days | varchar(10) | no

## booking

Field | Type | Null | Key | Extra
--- | --- | --- | --- | ---
name | varchar(10) | no | primary
start_date | date | no
end_date | date | no

## calendar_date

Field | Type | Null | Key | Extra
--- | --- | --- | --- | ---
day | date | no | primary
schedule_type | varchar(10) | no
schedule_scenario | varchar(10) | no
booking_name | varchar(10) | no | foreign

## route

Field | Type | Null | Key | Extra
--- | --- | --- | --- | ---
name | varchar(10) | no | primary
description | varchar(100) | no
color | varchar(10) | yes

## service_type

Field | Type | Null | Key | Extra
--- | --- | --- | --- | ---
id | int | no | primary | auto_increment
booking_name | varchar(10) | no | foreign
name | varchar(100) | no
schedule_type | varchar(10) | no
schedule_scenario | int | no

## shift

Field | Type | Null | Key | Extra
--- | --- | --- | --- | ---
hastus_id | int | no | primary
block_hastus_id | int | no | foreign
name | varchar(10) | no
start_time | varchar(10) | no
end_time | varchar(10) | no
start_location | varchar(10) | yes
end_location | varchar(10) | yes

## stop

Field | Type | Null | Key | Extra
--- | --- | --- | --- | ---
hastus_id | int | no | primary
name | varchar(100) | no
place | varchar(10) | yes
stp_rte_form | varchar(100) | yes
latitude | decimal(17,15) | no
longitude | decimal(17,15) | no
is_public | tinyint(1) | yes

## trip

Field | Type | Null | Key | Extra
--- | --- | --- | --- | ---
hastus_id | int | no | primary
block_hastus_id | int | no | foreign
start_time | varchar(10) | no
end_time | varchar(10) | no
route_name | varchar(10) | yes
description | varchar(10) | yes

## trip_stop

Field | Type | Null | Key | Extra
--- | --- | --- | --- | ---
id | int | no | primary | auto_increment
trip_hastus_id | int | no | foreign
stop_hastus_id | int | no | foreign
description | varchar(100) | yes
time | varchar(10) | no
distance | decimal(6,1) | no
sequence_number | int | no