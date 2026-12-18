<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f47dg8bxz.css';
import '../../css/i/ivjprnb2z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f47dg8bxz"/><line x1="4.6" x2="10.9" y1="14.5" y2="14.5"/><path class="ivjprnb2z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pronunciation" /></template>
