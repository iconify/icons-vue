<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w9hlx7bwi.css';
import '../../css/s/s56ivfbsu.css';
import '../../css/s/skdcvdbuu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="w9hlx7bwi"/><path class="s56ivfbsu"/><path class="skdcvdbuu"/><path class="w9hlx7bwi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ball-wave-duotone" /></template>
