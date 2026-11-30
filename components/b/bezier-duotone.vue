<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/riira9pvx.css';
import '../../css/l/le55sybqk.css';
import '../../css/o/odu51tbkx.css';
import '../../css/n/nrw1tbcax.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="riira9pvx"/><path class="le55sybqk"/><path class="odu51tbkx"/><path class="riira9pvx"/><path class="nrw1tbcax"/><path class="le55sybqk"/><path class="odu51tbkx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bezier-duotone" /></template>
