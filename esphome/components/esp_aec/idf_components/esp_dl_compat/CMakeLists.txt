# Same approach as upstream n-IA-hane/esphome-audio-stack v2026.12.1 (MIT).
idf_component_register(REQUIRES espressif__esp-dl)

if(IDF_VERSION_MAJOR GREATER_EQUAL 6)
  # esp-dl 3.3.13 uses uint32_t in dl_define.hpp without including <stdint.h>,
  # and the GCC in ESP-IDF 6 no longer supplies it through <string>. Fixed in
  # esp-dl 3.3.16, which esp-sr 2.6.2 does not accept. Add the header to this
  # one library's C++ sources only.
  idf_component_get_property(esp_dl_lib espressif__esp-dl COMPONENT_LIB)
  target_compile_options(${esp_dl_lib} PRIVATE
                         "$<$<COMPILE_LANGUAGE:CXX>:-include>"
                         "$<$<COMPILE_LANGUAGE:CXX>:stdint.h>")
endif()
