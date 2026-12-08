# --- Version ------------------------------------------------------------
# src/CMakeLists.txt 1.1.20

# --- Version history ----------------------------------------------------
# v1.1.20: The application icon is art/chrono-calc.svg (G-51), for the window, the About box and the packages
# v0.9.14: ui/aboutbox (Help > About Chrono Calc), ui/programicon (the icon, drawn with QtSvg from packaging/chrono-calc.svg,
#          built into the program)
# v0.8.13: core/unitconversion (the units), core/unitconverter (the panel), ui/sidepanels (the panels beside the calculator);
#          core/calendar, core/datecalculation, core/datecalculator (the Date calculation panel); core/worksheets,
#          core/worksheetcalculator (the Worksheets)
# v0.5.12: core/historyedit (reads an edited history entry)
# v0.4.11: core/statistics (the statistic functions), ui/statisticsparts (the list and its selection buttons)
# v0.3.10: ui/keyboardlayouts with XKB, xcb and Wayland (which layout a key comes from)
# v0.3.8: ui/scientificparts is ui/viewparts (choices, the bit display)
# v0.2.7: The Scientific view: core/layout (every view), core/view.h; ui/scientificparts
# v0.1.6: The Standard view: core has the layout, the menus and the colours; ui the window, the display, the buttons, the look
# v0.0.4: core holds the engine wrapper, the command registry and the typed keys; chrono-calc-cli
# v0.0.2: Initial: the layers core, ui and app (D-011)

# core: plain C++, no Qt (D-011)
add_library(chrono_calc_core STATIC core/version.cpp core/enginetexts.cpp core/commands.cpp core/calculator.cpp core/keys.cpp
    core/statistics.cpp core/historyedit.cpp core/unitconversion.cpp core/unitconverter.cpp
    core/calendar.cpp core/datecalculation.cpp core/datecalculator.cpp core/worksheets.cpp core/worksheetcalculator.cpp
    core/menus.cpp core/layout.cpp)
target_include_directories(chrono_calc_core PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(chrono_calc_core PUBLIC chrono_calc_engine)
target_compile_definitions(chrono_calc_core PRIVATE CHRONO_CALC_VERSION="${PROJECT_VERSION}")
chrono_calc_strict(chrono_calc_core)

# ui: Qt Widgets, on top of core
add_library(chrono_calc_ui STATIC ui/mainwindow.cpp ui/mainwindow.h ui/calcbutton.cpp ui/calcbutton.h
    ui/displaypanel.cpp ui/displaypanel.h ui/look.cpp ui/look.h ui/fonts.cpp ui/fonts.h ui/viewparts.cpp ui/viewparts.h
    ui/keyboardlayouts.cpp ui/keyboardlayouts.h ui/statisticsparts.cpp ui/statisticsparts.h ui/sidepanels.cpp ui/sidepanels.h
    ui/aboutbox.cpp ui/aboutbox.h ui/programicon.cpp ui/programicon.h)
set_target_properties(chrono_calc_ui PROPERTIES AUTOMOC ON)
target_link_libraries(chrono_calc_ui PUBLIC chrono_calc_core Qt6::Widgets Qt6::Svg)
# The program's icon, art/chrono-calc.svg (G-51), the same file the packages install, built into the program
qt_add_resources(chrono_calc_ui "programicon" PREFIX "/" BASE "${PROJECT_SOURCE_DIR}/art"
    FILES "${PROJECT_SOURCE_DIR}/art/chrono-calc.svg")
# The keyboard layouts of Linux (ui/keyboardlayouts): XKB, and the X11 and Wayland connections that give them
find_package(PkgConfig REQUIRED)
pkg_check_modules(CHRONO_CALC_KEYBOARD REQUIRED IMPORTED_TARGET xkbcommon xcb wayland-client)
target_link_libraries(chrono_calc_ui PRIVATE PkgConfig::CHRONO_CALC_KEYBOARD)
chrono_calc_strict(chrono_calc_ui)

# app: the program itself
add_executable(chrono-calc app/main.cpp)
target_link_libraries(chrono-calc PRIVATE chrono_calc_ui)
chrono_calc_strict(chrono-calc)

# chrono-calc-cli: the calculator without a screen, for tests and quick checks (task 0.4)
add_executable(chrono-calc-cli app/cli.cpp)
target_link_libraries(chrono-calc-cli PRIVATE chrono_calc_core)
chrono_calc_strict(chrono-calc-cli)
