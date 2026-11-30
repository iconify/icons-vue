<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pjpofbchx.css';
import '../../css/z/zv-d4d89x.css';
import '../../css/h/hjfrwcbak.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pjpofbchx"/><path class="zv-d4d89x"/><path class="hjfrwcbak"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:external-duotone" /></template>
