include $(TOPDIR)/rules.mk

PKG_NAME:=honk-bin
PKG_VERSION:=0.1.0-beta.7
PKG_RELEASE:=1

PKG_SOURCE:=honk-core-v$(PKG_VERSION)-aarch64-unknown-linux-musl-full.tar.gz
PKG_SOURCE_URL:=https://github.com/daeuniverse/honk/releases/download/v$(PKG_VERSION)
PKG_HASH:=skip

PKG_LICENSE:=GPL-3.0-only
PKG_MAINTAINER:=OpenONU

include $(INCLUDE_DIR)/package.mk

define Package/honk-bin
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=honk-core prebuilt (aarch64 musl full + doona)
  URL:=https://github.com/daeuniverse/honk
  DEPENDS:=+kmod-veth +kmod-sched-core +kmod-sched-bpf \
           +kmod-nft-core +kmod-nft-queue +kmod-nfnetlink-queue \
           +kmod-nf-conntrack +v2ray-geoip +v2ray-geosite
  # 内核已内置 BTF 时不强制 vmlinux-btf 包
endef

define Package/honk-bin/description
  Prebuilt honk-core (musl full) for OpenONU RTL9617C.
endef

define Build/Compile
	true
endef

define Package/honk-bin/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/honk-core $(1)/usr/bin/honk-core

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/honk.init $(1)/etc/init.d/honk

	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) ./files/honk.config $(1)/etc/config/honk

	$(INSTALL_DIR) $(1)/etc/honk
	$(INSTALL_CONF) ./files/config.dae $(1)/etc/honk/config.dae

	$(INSTALL_DIR) $(1)/usr/share/honk
	$(LN) ../v2ray/geoip.dat $(1)/usr/share/honk/geoip.dat
	$(LN) ../v2ray/geosite.dat $(1)/usr/share/honk/geosite.dat
endef

$(eval $(call BuildPackage,honk-bin))
