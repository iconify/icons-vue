<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="du2m_4z1u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-foldable-fill" /></template>
<style>
.du2m_4z1u {
  fill: currentColor;
  d: path("M11 2v20h-.86q-.28 0-.549-.077l-5.415-1.547A3 3 0 0 1 2 17.491V6.509a3 3 0 0 1 2.176-2.885l5.415-1.547Q9.86 2 10.14 2Zm2 20V2h.86q.28 0 .549.077l5.415 1.547A3 3 0 0 1 22 6.509v10.982a3 3 0 0 1-2.176 2.885l-5.415 1.547a2 2 0 0 1-.549.077ZM6.01 6H6a1 1 0 0 0 0 2h.01a1 1 0 0 0 0-2");
}

</style>
