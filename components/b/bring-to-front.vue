<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/wetoe6pcg.css';
import '../../css/u/ul4rshbth.css';
import '../../css/p/pc_oi3nvv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wetoe6pcg"/><path class="ul4rshbth"/><path class="pc_oi3nvv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bring-to-front" /></template>
