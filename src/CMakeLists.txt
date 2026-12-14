add_subdirectory(math)
add_subdirectory(system)
add_subdirectory(3D)
add_subdirectory(project)
add_subdirectory(gui)

add_executable(openshoedesigner WIN32 main.cpp)

file(GLOB files_openshoedesigner "./*.cpp")
list(REMOVE_ITEM files_openshoedesigner "${CMAKE_CURRENT_SOURCE_DIR}/main.cpp")
target_sources(openshoedesigner PRIVATE ${files_openshoedesigner})

find_package(wxWidgets REQUIRED COMPONENTS core base)
include(UsewxWidgets)

if(MSVC)
  target_link_libraries(openshoedesigner
    PRIVATE
      $<LINK_LIBRARY:WHOLE_ARCHIVE,gui,project,library_3d,library_math,library_system>
      ${wxWidgets_LIBRARIES}
  )
else()
  target_link_libraries(openshoedesigner 
    PRIVATE
      gui
      project
      library_3d
      library_math
      library_system
      ${wxWidgets_LIBRARIES}
  )
endif()
