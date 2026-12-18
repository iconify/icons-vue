<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r8wxzetms.css';
import '../../css/q/qexqi5bar.css';
import '../../css/p/p2a29tbjw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r8wxzetms"/><circle class="qexqi5bar"/><path class="p2a29tbjw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:nurse" /></template>
