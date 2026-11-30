<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xei8c9bam.css';
import '../../css/c/czfs7wbhe.css';
import '../../css/w/wrte12bjr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xei8c9bam"/><path class="czfs7wbhe"/><path class="czfs7wbhe"/><path class="wrte12bjr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:user-round-duotone" /></template>
