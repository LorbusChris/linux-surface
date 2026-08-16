# COPR entry point for building kernel-surface.
#
# COPR clones this repository and runs `make -f .copr/Makefile srpm outdir=...`
# with the source_build_method set to make_srpm, which runs privileged enough to
# install its own build dependencies.
#
# The actual work is already implemented upstream: build-linux-surface.py picks
# the patch series and config matching PACKAGE_TAG, and build-ark.py clones
# kernel-ark, applies them and runs `make dist-srpm`. All this target has to do
# is provide the dependencies and a git identity for the `git am` calls.

srpm:
	dnf -y install git make gcc flex bison bzip2 dwarves xz rpm-build \
		python3 python3-pyyaml rust rust-src bindgen rustfmt \
		openssl-devel elfutils-libelf-devel bc kmod

	# build-ark.py drives kernel-ark with `git am` and `git commit`, which
	# refuse to run without an identity configured.
	git config --global user.email "copr@build"
	git config --global user.name "COPR Build"

	# Secure Boot keys are not available here, so the kernel is signed with
	# the Red Hat test keys and will not boot with Secure Boot enabled. The
	# script only prompts about that on a tty, so it does not block in COPR.
	cd pkg/fedora/kernel-surface && \
		python3 build-linux-surface.py --mode srpm --outdir "$(outdir)"
