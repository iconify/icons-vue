<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/a/at6v2z1pt.css';
import '../../css/k/k5cuun4bu.css';
import '../../css/f/f19t7-6vf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><circle class="at6v2z1pt"/><circle class="k5cuun4bu"/><circle class="f19t7-6vf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:more-circle" /></template>
