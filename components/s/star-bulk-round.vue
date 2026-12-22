<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bogz2rdha"/><path class="gx4ypu-qm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:star-bulk-round" /></template>
<style>
.bogz2rdha {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m18.641 8.51l2.51.359A1.499 1.499 0 0 1 22 11.414l-3.929 3.929l.751 4.506a1.509 1.509 0 0 1-2.164 1.598L12 19.118l-4.658 2.329a1.508 1.508 0 0 1-2.164-1.598l.751-4.506L2 11.414a1.499 1.499 0 0 1 .849-2.545l5.491-.785l2.318-4.637a1.5 1.5 0 0 1 2.684 0l2.318 4.637Z");
}

.cuyn6tgcc {
  fill: currentColor;
}

.gx4ypu-qm {
  d: path("M21.151 8.869A1.499 1.499 0 0 1 22 11.414l-3.929 3.929l.751 4.506a1.509 1.509 0 0 1-2.164 1.598L12 19.118l-4.658 2.329a1.508 1.508 0 0 1-2.164-1.598l.751-4.506L2 11.414a1.499 1.499 0 0 1 .849-2.545l5.491-.785l2.318-4.637a1.5 1.5 0 0 1 2.684 0l2.318 4.637Zm-5.774 1.195a2 2 0 0 1-1.506-1.085L12 5.236l-1.871 3.743a2 2 0 0 1-1.506 1.085l-4.502.643l3.222 3.222a2 2 0 0 1 .559 1.743l-.593 3.555l3.797-1.898a2 2 0 0 1 1.788 0l3.797 1.898l-.593-3.555a2 2 0 0 1 .559-1.743l3.222-3.222Z");
}

</style>
