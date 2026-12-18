<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rn6-4lzfl.css';
import '../../css/g/gradl1bjs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rn6-4lzfl"/><line x1="13" x2="17" y1="12" y2="12"/><circle class="gradl1bjs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:tournament-bracket" /></template>
