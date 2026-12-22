<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dle92dbyt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cursor-not-allowed-fill-sharp" /></template>
<style>
.dle92dbyt {
  fill: currentColor;
  d: path("M15.316 6.051a1.001 1.001 0 0 1 .198 1.806l-4.785 2.872l-2.872 4.785a.998.998 0 0 1-1.806-.198l-4-12a1.001 1.001 0 0 1 1.265-1.265Zm4.239 7.117l.001.001h.001a4.606 4.606 0 1 1-5.108 7.665a4.606 4.606 0 0 1 5.105-7.667Zm-4.724 5.277l.002.003l2.67-4.005a2.606 2.606 0 0 0-2.672 4.002m4.336-2.893l-2.67 4.005l.003.001a2.605 2.605 0 0 0 2.667-4.006");
}

</style>
