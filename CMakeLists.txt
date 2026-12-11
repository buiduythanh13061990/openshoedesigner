cmake_minimum_required(VERSION 3.25)

project("openshoedesigner" DESCRIPTION "Open Source Shoe Design" VERSION 0.2 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

if(MSVC)
	add_compile_definitions(NOMINMAX)
endif()

set(SOURCE_DIR ${CMAKE_CURRENT_LIST_DIR}/src)

# Portable replacements for GNU/POSIX math constants used throughout the
# source tree. MSVC does not expose M_PI and related constants by default.
add_compile_definitions(
	M_PI=3.141592653589793238462643383279502884
	M_PI_2=1.570796326794896619231321691639751442
	M_PI_4=0.785398163397448309615660845819875721
	M_2_PI=0.636619772367581343075535053490057448
	M_SQRT1_2=0.707106781186547524400844362104849039
	M_SQRT2=1.414213562373095048801688724209698079
	M_LN2=0.693147180559945309417232121458176568
	M_LN10=2.302585092994045684017991454684364208
	M_E=2.718281828459045235360287471352662498
)

# Require out-of-source builds
file(TO_CMAKE_PATH "${PROJECT_BINARY_DIR}/CMakeLists.txt" LOC_PATH)
if(EXISTS "${LOC_PATH}")
    message(FATAL_ERROR "You cannot build in a source directory (or any directory with a CMakeLists.txt file). Please make a build subdirectory. Feel free to remove CMakeCache.txt and CMakeFiles.")
endif()

include(CTest)

add_subdirectory(src)

install(
	TARGETS openshoedesigner 
	EXPORT openshoedesigner
	RUNTIME DESTINATION ${CMAKE_CURRENT_LIST_DIR}
)
	