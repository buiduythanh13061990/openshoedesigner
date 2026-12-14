
add_subdirectory(math)
add_subdirectory(system)
add_subdirectory(3D)
add_subdirectory(project)
add_subdirectory(gui)

add_executable(openshoedesigner WIN32 main.cpp)

file(GLOB files_openshoedesigner "./*.cpp")
list(REMOVE_ITEM files_openshoedesigner "main.cpp")
target_sources(openshoedesigner PRIVATE ${files_openshoedesigner})

find_package(wxWidgets REQUIRED COMPONENTS core base)
include(UsewxWidgets)


target_link_libraries(openshoedesigner 
  PRIVATE
	gui
	project
	library_3d
	library_math
	library_system
	${wxWidgets_LIBRARIES}
)
