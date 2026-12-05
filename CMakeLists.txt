cmake_minimum_required(VERSION 3.23)
project(imageload LANGUAGES C)

add_library(imageload STATIC
	imageload.c
	jitter.c
	kos_jpeg_img.c
	kos_png_img.c
	readbmp.c
	readjpeg.c
	readpcx.c
	readpng.c
	writepng.c
)

if (KOS_ARCH STREQUAL dreamcast)
	target_sources(imageload PRIVATE
		kos_jpeg_texture.c
		kos_png_texture.c
	)
endif()

target_sources(imageload PUBLIC
	FILE_SET HEADERS TYPE HEADERS
	BASE_DIRS include
	FILES
	include/imageload.h
	include/jitterdefs.h
	include/kosjpeg.h
	include/kospng.h
)

find_package(PkgConfig REQUIRED)

pkg_check_modules(LIBJPEG REQUIRED libjpeg)
pkg_check_modules(LIBPNG REQUIRED libpng)

target_include_directories(imageload PUBLIC ${LIBJPEG_INCLUDE_DIRS} ${LIBPNG_INCLUDE_DIRS})
target_link_libraries(imageload PUBLIC ${LIBJPEG_LIBRARIES} ${LIBPNG_LIBRARIES})

install(TARGETS imageload FILE_SET HEADERS)
