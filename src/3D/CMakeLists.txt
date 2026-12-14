
file(GLOB files_library_3d "./*.cpp" "./glad/*.c")
add_library(library_3d STATIC ${files_library_3d})

target_compile_features(library_3d PRIVATE cxx_std_17)
if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
	target_compile_options(library_3d PRIVATE -Wno-write-strings)
endif()

find_package(PNG)
if(PNG_FOUND)
	target_compile_definitions(library_3d PRIVATE USE_LIBPNG)
endif()
find_package(JPEG)
if(JPEG_FOUND)
	target_compile_definitions(library_3d PRIVATE USE_LIBJPEG)
endif()

find_package (Eigen3 REQUIRED NO_MODULE)
target_compile_definitions(library_3d PRIVATE USE_EIGEN)

find_package(OpenGL REQUIRED)
find_package(GLEW REQUIRED)
find_package(libzip CONFIG REQUIRED)
target_compile_definitions(library_3d PRIVATE USE_LIBZIP)

find_package(wxWidgets REQUIRED COMPONENTS gl core base html xml adv ribbon propgrid)
include(UsewxWidgets)


target_link_libraries(library_3d
	${PNG_LIBRARIES}
	${JPEG_LIBRARIES}
	${OPENGL_LIBRARIES}
	${GLEW_LIBRARIES}
	${wxWidgets_LIBRARIES}
	Eigen3::Eigen
	libzip::zip
	library_math
)
