# QWMediaPlayer 构建脚本
cmake_minimum_required(VERSION 3.21)

project(QWMediaPlayer LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)          
set(CMAKE_CXX_STANDARD_REQUIRED ON) 

set(CMAKE_AUTOMOC ON)   # Q_OBJECT 类自动跑 moc
set(CMAKE_AUTORCC ON)   # .qrc 资源自动编译

find_package(Qt6 6.8 REQUIRED COMPONENTS Core Gui Widgets)  #Qt6 6.8以上的版本

add_executable(QWMediaPlayer
    QWMediaPlayer/main.cpp
    QWMediaPlayer/MainWidget.cpp
    QWMediaPlayer/CVlcPlayer.cpp
    QWMediaPlayer/CFrameLessWidgetBase.cpp
    QWMediaPlayer/CTitleBar.cpp
    QWMediaPlayer/VideoWidget.cpp
    QWMediaPlayer/CVideoWidgetTopWidget.cpp
    QWMediaPlayer/COpenFileButton.cpp
    QWMediaPlayer/CTimeSlider.cpp
    QWMediaPlayer/CRightPlayListWidget.cpp
    QWMediaPlayer/CPlayButtonGroupWidget.cpp
    QWMediaPlayer/CVolumeButton.cpp
    QWMediaPlayer/CVolumeSliderDialog.cpp
    QWMediaPlayer/CBottomCtrlBar.cpp
    QWMediaPlayer/QWMediaPlayer.qrc
)

set_target_properties(QWMediaPlayer PROPERTIES WIN32_EXECUTABLE TRUE) #非控制台程序

target_include_directories(QWMediaPlayer PRIVATE QWMediaPlayer)

target_compile_options(QWMediaPlayer PRIVATE /utf-8)  # 源码含中文注释

# VLC SDK 目录
set(VLC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/QWMediaPlayer/vlc-win64")

# VLC：头文件 + 导入库
target_include_directories(QWMediaPlayer PRIVATE ${VLC_DIR}/sdk/include)
target_link_directories(QWMediaPlayer PRIVATE ${VLC_DIR}/sdk/lib)
target_link_libraries(QWMediaPlayer PRIVATE
    Qt6::Core
    Qt6::Gui
    Qt6::Widgets
    libvlc
    libvlccore
)

# 生成后复制 VLC 运行时到 exe 旁
add_custom_command(TARGET QWMediaPlayer POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
        "${VLC_DIR}/libvlc.dll"
        "${VLC_DIR}/libvlccore.dll"
        "$<TARGET_FILE_DIR:QWMediaPlayer>"
    COMMAND ${CMAKE_COMMAND} -E copy_directory
        "${VLC_DIR}/plugins"
        "$<TARGET_FILE_DIR:QWMediaPlayer>/plugins"
)


