<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bx2al-ael.css';
import '../../css/s/syooriojl.css';
import '../../css/o/oa1awxblp.css';
import '../../css/p/pxckhl6mu.css';
import '../../css/m/mln6_4b4f.css';
import '../../css/b/b1y7ktbrk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="bx2al-ael"/><path class="syooriojl"/><path class="oa1awxblp"/><path class="pxckhl6mu"/><path class="mln6_4b4f"/><path class="b1y7ktbrk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:globe-x-duotone" /></template>
