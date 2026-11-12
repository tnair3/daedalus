set(SHADER_SOURCES
        ${CMAKE_CURRENT_SOURCE_DIR}/Graphics/Shaders/triangle.vert
        ${CMAKE_CURRENT_SOURCE_DIR}/Graphics/Shaders/triangle.frag
)

# Static Library
add_library(EngineShaders STATIC ${SHADER_SOURCES})

set(SHADER_OUTPUT_DIR "${CMAKE_SOURCE_DIR}/Build/engine/shaders")
set(SPIRV_BINARY_FILES "")

foreach(SHADER ${SHADER_SOURCES})
    get_filename_component(FILE_NAME ${SHADER} NAME)
    set(SPIRV_OUTPUT "${SHADER_OUTPUT_DIR}/${FILE_NAME}.spv")

    add_custom_command(
            OUTPUT ${SPIRV_OUTPUT}
            COMMAND ${CMAKE_COMMAND} -E make_directory ${SHADER_OUTPUT_DIR}
            COMMAND Vulkan::glslc ${SHADER} -o ${SPIRV_OUTPUT}
            DEPENDS ${SHADER}
            COMMENT "Compiling Vulkan Shader: ${FILE_NAME} -> ${FILE_NAME}.spv"
    )

    list(APPEND SPIRV_BINARY_FILES ${SPIRV_OUTPUT})
endforeach()