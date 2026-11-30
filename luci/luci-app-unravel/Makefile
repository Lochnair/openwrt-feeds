# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2026 Nils Andreas Svee

include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-unravel
PKG_VERSION:=0.3.0
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/Lochnair/luci-app-unravel
PKG_SOURCE_VERSION:=1136fed8e744e8ac439d4fd1ac4b96a7625ffa56

PKG_MAINTAINER:=Nils Andreas Svee <me@lochnair.net>
PKG_LICENSE:=Apache-2.0

# luci.mk only installs htdocs/ and root/ found next to this Makefile, so it
# cannot build from a downloaded source. This does the same install itself.
include $(INCLUDE_DIR)/package.mk

define Package/luci-app-unravel
  SECTION:=luci
  CATEGORY:=LuCI
  SUBMENU:=3. Applications
  TITLE:=LuCI support for unRAVEL
  DEPENDS:=+luci-base +unravel
  PKGARCH:=all
  URL:=https://github.com/Lochnair/luci-app-unravel
endef

define Package/luci-app-unravel/description
  Configure unRAVEL instances, laws and reflectors, and see each instance's
  shaper rates and traffic.
endef

define Build/Compile
endef

define Package/luci-app-unravel/install
	$(INSTALL_DIR) $(1)/www
	$(CP) $(PKG_BUILD_DIR)/htdocs/* $(1)/www/
	$(INSTALL_DIR) $(1)/usr/share
	$(CP) $(PKG_BUILD_DIR)/root/usr/share/* $(1)/usr/share/
endef

# As luci.mk does: drop LuCI's caches and make rpcd load the new ACL.
define Package/luci-app-unravel/postinst
#!/bin/sh
[ -n "$${IPKG_INSTROOT}" ] || {
	rm -f /tmp/luci-indexcache.*
	rm -rf /tmp/luci-modulecache/
	killall -HUP rpcd 2>/dev/null
	exit 0
}
endef

$(eval $(call BuildPackage,luci-app-unravel))
