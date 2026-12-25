#!/usr/bin/env sh
# Lightweight Gradle bootstrap for Codemagic; downloads the pinned distribution on first run.
APP_HOME=$(CDPATH= cd -- "$(dirname -- "$0")" && pwd)
GRADLE_USER_HOME=${GRADLE_USER_HOME:-$HOME/.gradle}
VERSION=8.9
DIST="$GRADLE_USER_HOME/xenoflow-gradle/gradle-$VERSION"
if [ ! -x "$DIST/bin/gradle" ]; then
  mkdir -p "$GRADLE_USER_HOME/xenoflow-gradle"
  ARCHIVE="$GRADLE_USER_HOME/xenoflow-gradle/gradle-$VERSION-bin.zip"
  if [ ! -f "$ARCHIVE" ]; then
    curl -fL "https://services.gradle.org/distributions/gradle-$VERSION-bin.zip" -o "$ARCHIVE"
  fi
  unzip -q -o "$ARCHIVE" -d "$GRADLE_USER_HOME/xenoflow-gradle"
fi
exec "$DIST/bin/gradle" -p "$APP_HOME" "$@"
