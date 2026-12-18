<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f19k91bli.css';
import '../../css/b/bckpzvblb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f19k91bli"/><line x1="5" x2="19" y1="13.25" y2="13.25"/><line x1="5" x2="19" y1="17.25" y2="17.25"/><path class="bckpzvblb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pancakes" /></template>
