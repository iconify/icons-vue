<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/h9c2xev1z.css';
import '../../css/x/x843c9xne.css';
import '../../css/w/w_utbpmqs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="h9c2xev1z wm-k"/><path class="wm-a x843c9xne"/><path class="w_utbpmqs wm-deco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:gallery-horizontal-solid" /></template>
