<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/m0ejx4bcs.css';
import '../../css/w/wi4ith0nd.css';
import '../../css/h/h6_bi0bnd.css';
import '../../css/s/stvxzvfvb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="m0ejx4bcs"/><path class="wi4ith0nd wm-a"/><path class="h6_bi0bnd wm-a"/><path class="stvxzvfvb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:lamp-ceiling-duo" /></template>
