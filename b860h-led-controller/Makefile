DTC=dtc
DTS=meson-gxl-s905x-b860h.dts
DTB=meson-gxl-s905x-b860h.dtb

all: $(DTB)

$(DTB): $(DTS)
	$(DTC) -I dts -O dtb -o $@ $<

clean:
	rm -f $(DTB)

install: $(DTB)
	cp $(DTB) /boot/dtb/amlogic/
	cp b860h-led /usr/local/bin/
	chmod +x /usr/local/bin/b860h-led
	cp b860h-led-controller.service /etc/systemd/system/
	systemctl daemon-reload
	systemctl enable --now b860h-led-controller

uninstall:
	systemctl disable --now b860h-led-controller
	rm -f /etc/systemd/system/b860h-led-controller.service
	rm -f /usr/local/bin/b860h-led
	rm -f /boot/dtb/amlogic/$(DTB)
	cp /boot/dtb/amlogic/$(DTB).bak /boot/dtb/amlogic/$(DTB) 2>/dev/null || true

.PHONY: all clean install uninstall
