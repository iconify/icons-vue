<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n1lsf0bnc.css';
import '../../css/b/b2dksbbko.css';
import '../../css/b/bg4qp2emn.css';
import '../../css/b/bx538ccpg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="n1lsf0bnc"><path class="b2dksbbko"/><path class="bg4qp2emn wm-a"/><path class="bx538ccpg wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:toaster-solid" /></template>
