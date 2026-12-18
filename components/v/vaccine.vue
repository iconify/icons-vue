<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/ghkt9rbti.css';
import '../../css/d/d10qwztjd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ghkt9rbti"/><path class="d10qwztjd"/><line x1="13.66" x2="15.36" y1="10.34" y2="8.64"/><line x1="8.86" x2="12.82" y1="11.18" y2="15.14"/><line x1="10.84" x2="9.42" y1="13.16" y2="14.58"/><line x1="8.43" x2="10.41" y1="13.59" y2="15.57"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:vaccine" /></template>
