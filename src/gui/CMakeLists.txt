
file(GLOB files_gui "./*.cpp")
add_library(gui STATIC ${files_gui})

target_compile_features(gui PRIVATE cxx_std_17)
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
	target_compile_options(gui PRIVATE -Wno-write-strings)
endif()

find_package(wxWidgets REQUIRED COMPONENTS gl core base html xml adv stc aui ribbon propgrid)
if(wxWidgets_USE_FILE) # not defined in CONFIG mode
    include(${wxWidgets_USE_FILE})
endif()

target_link_libraries(gui
	# ${PNG_LIBRARIES}
	# ${OPENGL_LIBRARIES}
	${wxWidgets_LIBRARIES}
)
