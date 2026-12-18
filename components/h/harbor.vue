<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c15actb7e.css';
import '../../css/s/s3m4uebxm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="c15actb7e"/><line x1="12" x2="12" y1="6" y2="15.5"/><line x1="9" x2="15" y1="8.5" y2="8.5"/><path class="s3m4uebxm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:harbor" /></template>
