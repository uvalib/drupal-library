
# build the target container
#
# PHP2Shell (PHP 8.4.27 or later), then GHSA-8w5p-3fr7-83xp / CVE-2026-128988 (PHP 8.4.29 or later), and the Drupal
# core security releases (SA-CORE-2026-014, -017, -018, -019; core 10.6.23, then Drupal 11.4.14; SA-CORE-2026-020 in 11.4.15).
# Pin a tag Docker still rebuilds: once a newer core ships, the old core's tag stops getting PHP releases (11.4.14 stayed on
# PHP 8.4.28). This pinned tag carries a patched PHP; the base image's own Drupal version does not
# matter, because core is installed from composer.lock below (keep the two in step). Docker Hub is used directly as a precaution: the
# ECR public mirror trails Docker Hub at times (and rate-limits anonymous reads), and at the time
# of writing it was not confirmed to have this tag. The mirror's digests for this tag have since
# matched Docker Hub's; ./scripts/check-php-base-image.sh --verify compares the two. Moving back
# to public.ecr.aws/docker/library is fine when it does.
FROM docker.io/library/drupal:11.4.15-php8.4-apache

# simplesamlphp/xml-common (SimpleSAMLphp 2.5, required on Drupal 11) needs ext-bcmath, which the
# official drupal image does not ship; without it `composer install` fails the platform check.
# (This must stay above `composer install` below, which enforces the platform requirements.)
RUN docker-php-ext-install bcmath

# update the packages
RUN apt-get -y update && apt-get -y upgrade && apt-get -y install default-mysql-client git less vim msmtp-mta \
	&& apt-get -y install rsync

# Show the PHP version in every build log, so it is obvious whether the base image
# has picked up a security release.
RUN php -v | head -1

# set the timezone appropriatly.
# NOTE: must be America/New_York, not UTC. SimpleSAMLphp runs in-process here (via
# simplesamlphp_auth) and its config reads 'timezone' => getenv('TZ') ?: 'UTC', then calls
# date_default_timezone_set() on every authenticated request -- clobbering Drupal's own
# America/New_York and skewing all timestamps by the ET offset. See
# docs/incidents/2026-07-10-scheduler-timezone-utc-clobber.md
ENV TZ=America/New_York
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# Specify home
ENV APP_HOME /drupal-library
WORKDIR $APP_HOME

# Move in necessary assets
COPY package/data/container_bash_profile /root/.profile
COPY package/data/etc/msmtprc /etc/msmtprc
COPY package/data/usr/local/bin/msmtp-local-maildir-write.sh /usr/local/bin
COPY package/data/opt/drupal/composer.json /opt/drupal/composer.json
COPY package/data/opt/drupal/composer.lock /opt/drupal/composer.lock
COPY package/data/opt/drupal/web/sites/default/settings.php /opt/drupal/web/sites/default/settings.php
COPY package/data/etc/apache2/sites-enabled/000-default.conf /etc/apache2/sites-enabled/000-default.conf

# REBUILD DRUPAL
# 1. checkout the github managed parts:
#	a. custom themes (v1 + v2; switch in Drupal Appearance)
#	b. custom modules
#	c. /opt/drupal/config
# 2. composer install -- we can experiment with special flags here (production vs development build e.g.)

RUN a2enmod proxy
RUN a2enmod proxy_http
RUN a2enmod headers

RUN git clone https://github.com/uvalib/uvalib-drupal-theme.git /opt/drupal/web/themes/uvalib-drupal-theme
RUN git clone https://github.com/uvalib/uvalib_drupal_theme_2026.git /opt/drupal/web/themes/custom/uvalib_drupal_theme_2026
RUN git clone https://github.com/uvalib/drupal_jsonapi_search_api_extension.git /opt/drupal/web/modules/custom/drupal_jsonapi_search_api_extension
RUN git clone https://github.com/uvalib/drupal-uvaldap-module.git /opt/drupal/web/modules/uvaldap
RUN git clone https://github.com/uvalib/drupal-library.git /opt/drupal/util/drupal-library
RUN ln -s /opt/drupal/util/drupal-library/package/data/opt/drupal/config /opt/drupal/config
RUN ln -s /opt/drupal/util/drupal-library/local/ddev/patches /opt/drupal/patches
RUN ln -s /opt/drupal/util/drupal-library/package/data/opt/drupal/vendor-archive /opt/drupal/vendor-archive

# devops docs: the pre-built static mkdocs site (static/) is committed to this
# repo, so the clone above already contains it -- just symlink the module in.
# Rebuild static/ locally with scripts/build-docs.sh after editing docs/.
RUN ln -s /opt/drupal/util/drupal-library/package/data/opt/drupal/web/modules/custom/devops_docs /opt/drupal/web/modules/custom/devops_docs

# uvalib_block_guard: per-block fault isolation (a block that throws is logged and
# skipped instead of 500ing the page). Ships disabled; enable per environment.
RUN ln -s /opt/drupal/util/drupal-library/package/data/opt/drupal/web/modules/custom/uvalib_block_guard /opt/drupal/web/modules/custom/uvalib_block_guard

# The prod host's `drush cex --commit` cron (every 2h, see root's crontab) commits config
# export changes from inside this container. Without these, git refuses to operate on the
# bind-mounted config/sync checkout ("dubious ownership") and has no author identity to commit
# with -- both errors are silent to the cron's MAILTO, so this broke unnoticed for ~2 months.
RUN git config --system --add safe.directory /opt/drupal/util/drupal-library/package/data/opt/drupal/config/sync
RUN git config --system --add safe.directory /opt/drupal/config/sync
RUN git config --system user.email "ys2n@virginia.edu"
RUN git config --system user.name "ys2n"

RUN cd /opt/drupal && ls -l
RUN cd /opt/drupal && ls -la vendor-archive/
RUN cd /opt/drupal && composer install --no-dev --optimize-autoloader

COPY package/data/opt/drupal/scripts/pull-uvalib-drupal-theme /opt/drupal/scripts/pull-uvalib-drupal-theme
RUN chmod +x /opt/drupal/scripts/pull-uvalib-drupal-theme

# Eventually we will want to make this configurable outside the container
COPY package/data/usr/local/etc/php/php.ini-production /usr/local/etc/php/php.ini

# install other dependancies
RUN pecl install apcu && docker-php-ext-enable apcu

# Add the build tag
ARG BUILD_TAG
RUN test -n "$BUILD_TAG" && touch $APP_HOME/buildtag.build-$BUILD_TAG || touch $APP_HOME/buildtag.build-0

#
# end of file
#
