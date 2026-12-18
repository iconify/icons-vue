<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c-mkgshtn.css';
import '../../css/p/phwc9g3ci.css';
import '../../css/r/rwxqhu2lx.css';
import '../../css/c/cdwt5mbfp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="c-mkgshtn"/><path class="phwc9g3ci"/><line x1="9" x2="9" y1="10" y2="13.5"/><line x1="3.5" x2="20.5" y1="13.5" y2="13.5"/><circle class="rwxqhu2lx"/><circle class="cdwt5mbfp"/><line x1="2.75" x2="21.25" y1="21" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:camera-dolly" /></template>
