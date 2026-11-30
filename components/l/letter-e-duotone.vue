<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fmxc6wbfc.css';
import '../../css/j/jru2u_b2g.css';
import '../../css/b/bxl0r0b3f.css';
import '../../css/y/ydinxmf-y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fmxc6wbfc"/><path class="jru2u_b2g"/><path class="bxl0r0b3f"/><path class="ydinxmf-y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:letter-e-duotone" /></template>
