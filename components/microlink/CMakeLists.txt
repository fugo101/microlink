set(SRCS
    "src/microlink.c"
    "src/ml_coord.c"
    "src/ml_coord_tls.c"
    "src/ml_derp.c"
    "src/ml_net_io.c"
    "src/ml_wg_mgr.c"
    "src/ml_stun.c"
    "src/ml_noise.c"
    "src/ml_h2.c"
    "src/ml_udp.c"
    "src/ml_filter.c"
    "src/ml_routes.c"
    "src/ml_nat66.c"
    "src/ml_ota.c"
    "src/ml_tcp.c"
    "src/ml_peer_nvs.c"
    "src/nacl_box.c"
    "src/ml_zerocopy.c"
    "src/ml_cellular.c"
    "src/ml_at_socket.c"
    "src/ml_at_validate.c"
    "src/ml_net_switch.c"
    "src/ml_config_httpd.c"
)

if(CONFIG_ML_WG_TS_PERSIST)
    list(APPEND SRCS "src/ml_wg_ts_nvs.c")
endif()

# WireGuard (wireguard-lwip, BSD-3-Clause) is a separate component,
# wireguard_lwip: the components/wireguard_lwip submodule in a clone of this
# repository (fugo101/wireguard-lwip), or the fugo101/wireguard_lwip registry
# dependency (see idf_component.yml). It also provides the X25519, BLAKE2s and
# ChaCha20-Poly1305 headers used by microlink.c, ml_noise.c and nacl_box.c.

set(REQUIRES
    nvs_flash
    esp_wifi
    esp_netif
    esp_event
    esp_timer
    lwip
    mbedtls
    driver
    esp_driver_uart
    esp_driver_gpio
    esp_driver_tsens
    esp_http_server
    app_update
    esp_app_format
    vfs
)

# ESP-IDF 6 no longer ships cJSON as the built-in `json` component; it comes
# from the component registry instead (see idf_component.yml).
if(IDF_VERSION_MAJOR GREATER_EQUAL 6)
    list(APPEND REQUIRES espressif__cjson)
else()
    list(APPEND REQUIRES json)
endif()

idf_component_register(
    SRCS ${SRCS}
    INCLUDE_DIRS
        "include"
        "src"
    REQUIRES ${REQUIRES}
    PRIV_REQUIRES
        wireguard_lwip
)

# CONFIG_ML_LOG_LEVEL_*: compile MicroLink's logs at their own level. A -D is
# seen before any esp_log.h include, unlike a #define in the sources.
if(CONFIG_ML_LOG_LEVEL AND NOT CONFIG_ML_LOG_LEVEL_DEFAULT)
    target_compile_definitions(${COMPONENT_LIB} PRIVATE LOG_LOCAL_LEVEL=${CONFIG_ML_LOG_LEVEL})
endif()

# Drive wireguard_lwip's log level from the same option, unless its own
# CONFIG_WIREGUARD_LOG_LEVEL is set (anything but Default wins there, and
# setting LOG_LOCAL_LEVEL here too would define it twice). The symbol only
# exists from wireguard_lwip 2.0, so with older versions this is a no-op.
#
# The component is named wireguard_lwip in a clone (the submodule) but
# fugo101__wireguard_lwip when it comes from the component registry. The
# component manager rewrites the short name in PRIV_REQUIRES, not in
# idf_component_get_property(), so look the real name up in BUILD_COMPONENTS.
if(CONFIG_WIREGUARD_LOG_LEVEL_DEFAULT AND CONFIG_ML_LOG_LEVEL AND NOT CONFIG_ML_LOG_LEVEL_DEFAULT)
    idf_build_get_property(ml_build_components BUILD_COMPONENTS)
    set(ml_wg_component "")
    foreach(ml_c ${ml_build_components})
        if(ml_c STREQUAL "wireguard_lwip" OR ml_c MATCHES "__wireguard_lwip$")
            set(ml_wg_component ${ml_c})
            break()
        endif()
    endforeach()
    if(ml_wg_component)
        idf_component_get_property(wg_lib ${ml_wg_component} COMPONENT_LIB)
        target_compile_definitions(${wg_lib} PRIVATE LOG_LOCAL_LEVEL=${CONFIG_ML_LOG_LEVEL})
    else()
        message(WARNING "microlink: CONFIG_ML_LOG_LEVEL is not Default, but no wireguard_lwip "
                        "component was found in BUILD_COMPONENTS, so its log level is left "
                        "as it is (set CONFIG_WIREGUARD_LOG_LEVEL instead)")
    endif()
endif()

# The DISCO crypto_box (XSalsa20-Poly1305, every DISCO packet) is hot code:
# build it with -O2 whatever the project-wide level is (-Os in the examples,
# -Og by default). Only a -O0 debugging build is left alone. The WireGuard
# crypto gets the same treatment in wireguard_lwip's own CMakeLists.txt.
if(NOT CONFIG_COMPILER_OPTIMIZATION_NONE)
    set_source_files_properties(src/nacl_box.c PROPERTIES COMPILE_OPTIONS "-O2")
endif()
