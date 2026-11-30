<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cpu4rf8nn.css';
import '../../css/k/k7m9xgq5r.css';
import '../../css/u/u7hmtxbzx.css';
import '../../css/o/oqdxdpjwb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="cpu4rf8nn"/><path class="k7m9xgq5r"/><path class="u7hmtxbzx"/><path class="oqdxdpjwb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:move-up-right-duotone" /></template>
