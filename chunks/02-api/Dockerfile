ARG base


FROM localhost:5000/android-cimg:cmdline AS cmdline
USER root

ARG SDK_VERSION
ENV ANDROID_HOME "${HOME}/.android-sdk"

# Install Android SDK Tools
RUN PLATFORM_PACKAGE="platforms;android-${SDK_VERSION}" && \
    if ! sdkmanager --list | awk '{ print $1 }' | grep -Fxq "${PLATFORM_PACKAGE}"; then \
        PLATFORM_PACKAGE=$(sdkmanager --list \
            | awk -v p="platforms;android-${SDK_VERSION%%.*}." \
                'index($1, p) == 1 && substr($1, length(p) + 1) ~ /^[0-9]+(\.[0-9]+)*$/ { print $1 }' \
            | sort -V | tail -1); \
    fi && \
    [ -n "${PLATFORM_PACKAGE}" ] && \
    yes | sdkmanager "${PLATFORM_PACKAGE}" && \
    BUILD_TOOLS_MAJOR=${SDK_VERSION%%.*} && \
    BUILD_TOOLS_PACKAGES=$(sdkmanager --list \
        | awk -v p="build-tools;${BUILD_TOOLS_MAJOR}." 'index($1, p) == 1 && $1 !~ /-rc/ { print $1 }' \
        | sort -u) && \
    [ -n "${BUILD_TOOLS_PACKAGES}" ] && \
    printf '%s\n' "${BUILD_TOOLS_PACKAGES}" \
        | while IFS= read -r pkg; do \
            yes | sdkmanager "${pkg}" || exit 1; \
          done && \
    mkdir -p ${ANDROID_HOME}/tool-packages && \
    mv ${ANDROID_HOME}/build-tools ${ANDROID_HOME}/tool-packages/ && \
    mv ${ANDROID_HOME}/platforms ${ANDROID_HOME}/tool-packages/


FROM ${base} AS android
USER root
# Dazzle does not rebuild a layer until one of its lines are changed. Increase this counter to rebuild this layer.
ENV TRIGGER_REBUILD=2

ENV ANDROID_HOME "${HOME}/.android-sdk"
COPY --from=cmdline ${ANDROID_HOME}/tool-packages/ ${ANDROID_HOME}/