1. implement functions defined in interface/interface.h under the header port to implement.
2. modify linker script to place .oscillator_struct and .usb_ram sections into ram that is dma accessible.
3. add board options to meson.options, and add folder into if else block in boards/meson.build.
