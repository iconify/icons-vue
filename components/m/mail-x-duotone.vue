<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/p-sw33blr.css';
import '../../css/o/orcc3n9gi.css';
import '../../css/i/ir-llcbeb.css';
import '../../css/d/dm9erwber.css';
import '../../css/l/l66__849w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="p-sw33blr"/><path class="orcc3n9gi"/><path class="ir-llcbeb"/><path class="dm9erwber"/><path class="l66__849w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mail-x-duotone" /></template>
