# Dylan's BetaFlight Configuration

```
# 

# diff all

# version
# Betaflight / STM32F7X2 (S7X2) 4.4.2 Jun  1 2023 / 08:37:20 (23d066d08) MSP API: 1.45

# config: YES

# start the command batch
batch start

# reset configuration to default settings
defaults nosave

board_name TMOTORF7
manufacturer_id TMTR
mcu_id 002c000d5632501720303236
signature 

# feature
feature -TELEMETRY

# serial
serial 1 64 115200 57600 0 115200

# aux
aux 0 0 4 1700 2100 0 0
aux 1 1 1 900 2100 0 0
aux 2 26 3 1700 2100 0 0

# master
set gyro_lpf1_static_hz = 87
set gyro_lpf2_static_hz = 175
set dyn_notch_count = 1
set dyn_notch_q = 500
set dyn_notch_min_hz = 150
set gyro_lpf1_dyn_min_hz = 87
set gyro_lpf1_dyn_max_hz = 175
set acc_lpf_hz = 10
set acc_calibration = 57,32,-5,1
set blackbox_sample_rate = 1/2
set dshot_bidir = ON
set motor_pwm_protocol = DSHOT600
set gps_provider = NMEA
set gps_rescue_ascend_rate = 500
set gps_rescue_ground_speed = 2000
set gps_rescue_descent_dist = 200
set gps_rescue_landing_alt = 5
set gps_rescue_throttle_max = 1600
set gps_rescue_throttle_hover = 1280
set gps_rescue_sanity_checks = RESCUE_SANITY_ON
set gps_rescue_throttle_p = 150
set gps_rescue_throttle_i = 20
set gps_rescue_throttle_d = 50
set gps_rescue_velocity_p = 80
set gps_rescue_velocity_i = 20
set gps_rescue_velocity_d = 15
set gps_rescue_yaw_p = 40
set simplified_gyro_filter_multiplier = 35
set osd_canvas_width = 30
set osd_canvas_height = 13
set debug_mode = DUAL_GYRO_SCALED

profile 0

profile 1

profile 2

profile 3

# restore original profile selection
profile 0

rateprofile 0

rateprofile 1

# rateprofile 1
set rateprofile_name = Dylan
set thr_mid = 60
set thr_expo = 80
set roll_rc_rate = 5
set pitch_rc_rate = 5
set yaw_rc_rate = 6
set roll_srate = 20
set pitch_srate = 20
set yaw_srate = 30
set throttle_limit_type = SCALE
set throttle_limit_percent = 50

rateprofile 2

rateprofile 3

# restore original rateprofile selection
rateprofile 1

# save configuration
save
# 
```