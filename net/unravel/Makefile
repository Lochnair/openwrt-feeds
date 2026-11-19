# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2023 Nils Andreas Svee

include $(TOPDIR)/rules.mk

PKG_NAME:=unravel
PKG_VERSION:=0.6.0_rc1
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/Lochnair/unravel
PKG_SOURCE_VERSION:=2c5d202470abbc36db13935678450757a7919984

PKG_MAINTAINER:=Nils Andreas Svee <me@lochnair.net>
PKG_LICENSE:=MPL

PKG_BUILD_DEPENDS:=rust/host
RUST_PKG_FEATURES:=irtt,uci,lua,ubus

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/rust/rust-package.mk

CARGO_PKG_ARGS += --no-default-features

CARGO_PKG_VARS += LUA_LIB=$(STAGING_DIR)/usr/lib LUA_LIB_NAME=lua

define Build/Compile
	$(call Build/Compile/Cargo,,)
endef

define Package/unravel
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=unRAVEL
  DEPENDS:=$(RUST_ARCH_DEPENDS) +liblua
  URL:=https://github.com/Lochnair/unravel
endef

define Package/unravel/description
  unRAVEL (Rate Adaptation Via Event-driven Logic) adjusts CAKE traffic shaping rates to keep latency under control on connections with fluctuating bandwidth
endef

define Package/unravel/install
	$(INSTALL_DIR) $(1)/etc/config $(1)/etc/unravel $(1)/etc/init.d $(1)/usr/sbin \
		$(1)/usr/share/unravel/laws $(1)/usr/share/rpcd/acl.d
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/bin/unravel $(1)/usr/sbin/unravel
	$(INSTALL_CONF) \
		$(PKG_BUILD_DIR)/reflectors.csv \
		$(1)/etc/unravel/reflectors.csv
	$(INSTALL_BIN) \
		$(PKG_BUILD_DIR)/dist/openwrt/unravel.init \
		$(1)/etc/init.d/unravel
	$(INSTALL_CONF) \
		$(PKG_BUILD_DIR)/dist/openwrt/unravel.config \
		$(1)/etc/config/unravel
	$(INSTALL_DATA) \
		$(PKG_BUILD_DIR)/dist/laws/cake.lua \
		$(1)/usr/share/unravel/laws/cake.lua
	$(INSTALL_DATA) \
		$(PKG_BUILD_DIR)/dist/openwrt/unravel.rpcd.json \
		$(1)/usr/share/rpcd/acl.d/unravel.json
endef

$(eval $(call RustBinPackage,unravel))
$(eval $(call BuildPackage,unravel))
