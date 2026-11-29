idf_component_register(SRCS "main.c"
                       INCLUDE_DIRS "."
                       PRIV_REQUIRES esp_driver_gpio esp_driver_uart esp_driver_rmt esp_timer esp_wifi
                                     esp_netif esp_event nvs_flash esp_http_client esp_adc)