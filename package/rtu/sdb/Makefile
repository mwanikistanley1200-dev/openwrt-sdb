include $(TOPDIR)/rules.mk

PKG_NAME:=sdb
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/mwanikistanley1200-dev/student-database.git
PKG_SOURCE_DATE:=2026-11-24-1
PKG_SOURCE_VERSION:=de72b1daa91698ec5c0c97fa728ed4996e685b0f
PKG_MIRROR_HASH:=skip

PKG_MAINTAINER:=Stanley Mwaniki<mwanikistanley1200@gmail.com>

include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
  SECTION:=RTU
  CATEGORY:=RTU
  DEPENDS:=
  TITLE:=Simple student database app
endef

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/bin
	$(CP) $(PKG_BUILD_DIR)/sdb $(1)/bin/
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
