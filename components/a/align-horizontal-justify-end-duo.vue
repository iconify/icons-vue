<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gg0ktwbmc.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pb3n620ay.css';
import '../../css/v/v97oa84as.css';
import '../../css/j/j6763ib0i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gg0ktwbmc secondary"/><g class="dt0cm9dhy primary"><path class="pb3n620ay"/><path class="v97oa84as"/><path class="j6763ib0i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:align-horizontal-justify-end-duo" /></template>
