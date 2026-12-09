# QWMediaPlayer 构建脚本
cmake_minimum_required(VERSION 3.21)

project(QWMediaPlayer LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)          
set(CMAKE_CXX_STANDARD_REQUIRED ON) 

set(CMAKE_AUTOMOC ON)   # Q_OBJECT 类自动跑 moc
set(CMAKE_AUTORCC ON)   # .qrc 资源自动编译

find_package(Qt6 REQUIRED COMPONENTS Core Gui Widgets)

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

target_include_directories(QWMediaPlayer PRIVATE QWMediaPlayer)

target_compile_options(QWMediaPlayer PRIVATE /utf-8)  # 源码含中文注释

# VLC：头文件 + 导入库
target_include_directories(QWMediaPlayer PRIVATE QWMediaPlayer/vlc-3.0.8-win64/sdk/include)
target_link_directories(QWMediaPlayer PRIVATE QWMediaPlayer/vlc-3.0.8-win64/sdk/lib)
target_link_libraries(QWMediaPlayer PRIVATE
    Qt6::Core
    Qt6::Gui
    Qt6::Widgets
    libvlc
    libvlccore
)
