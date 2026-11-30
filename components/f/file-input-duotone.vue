<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/g4ylxhs_s.css';
import '../../css/u/u-97tobaz.css';
import '../../css/b/boz1ay-3b.css';
import '../../css/i/irucmk9ur.css';
import '../../css/q/qdv8dcckf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="g4ylxhs_s"/><path class="u-97tobaz"/><path class="boz1ay-3b"/><path class="irucmk9ur"/><path class="qdv8dcckf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:file-input-duotone" /></template>
