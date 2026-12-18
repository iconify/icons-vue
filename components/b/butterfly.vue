<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gh9gn_bil.css';
import '../../css/f/f7hpmk9pn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gh9gn_bil"/><line x1="12" x2="12" y1="8.5" y2="17.5"/><path class="f7hpmk9pn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:butterfly" /></template>
