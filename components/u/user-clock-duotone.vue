<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/i/ioilykj6p.css';
import '../../css/r/roykyntwd.css';
import '../../css/g/ggcfx_i8m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ioilykj6p"/><path class="roykyntwd"/><path class="ggcfx_i8m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:user-clock-duotone" /></template>
