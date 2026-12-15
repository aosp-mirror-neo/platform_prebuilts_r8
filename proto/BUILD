load("//tools/base/bazel:proto.bzl", "java_proto_library")

# Actively required by //tools/vendor/google/keepgator: although keepgator uses
# R8 from @maven//:com.android.tools.r8 rather than //prebuilts/r8, the
# libraryanalyzerresult.proto schema is not published to gMaven. Keep this
# target and libraryanalyzerresult.proto intact and in sync with gMaven R8.
java_proto_library(
    name = "library_analyzer_java_proto",
    srcs = ["libraryanalyzerresult.proto"],
    visibility = [
        "//tools/vendor/google/keepgator:__subpackages__",
    ],
)
