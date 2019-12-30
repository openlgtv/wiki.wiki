The VPU (Video Processing Unit) is a multimedia coprocessor present in
all the LG TVs (supporting digital TV).

It permits H/W encoding and decoding of Audio and Video streams without
impacting the CPU or the GPU.

The GPU (which is a separate chip\!) is only used to render the 3D
applications/games/UI, and the output resolutions is **LESS** than the
VPU output resolution.

# Full HD Models (FHD)

  - VPU @1920x1080 (1080p)
  - GPU @1280x720 (720p)

# Ultra HD Models (4k UHD)

  - VPU @3840x2160 (4k)
  - GPU @1920x1080 (1080p)

# Components

  - Video decoder (vdec)
  - Audio decoder (sdec)

*Used in PVR transcoding:*

  - Video encoder (venc)
  - Audio encoder (senc)

# Kernel

The kernel contains an internal framebuffer mixer, that manages the
different framebuffer layers.

The userspace HAL contains a series of APIs to interact with this mixer
(showing layers, hiding layers, changing input/output sources, etc).

Due to this mechanism, it's possible to kill RELEASE and still have
video output, because the A/V routing is performed by the kernel, and
controlled by userspace