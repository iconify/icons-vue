<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xeh6xonkj.css';
import '../../css/d/djikrh2kz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xeh6xonkj"/><line x1="3.5" x2="21.25" y1="20.5" y2="20.5"/><path class="djikrh2kz"/><line x1="17" x2="18.5" y1="7" y2="7"/><line x1="17" x2="18.5" y1="10.5" y2="10.5"/><line x1="17" x2="18.5" y1="14" y2="14"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hybrid-work" /></template>
