<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tl26edbpj.css';
import '../../css/v/vt7otkb4d.css';
import '../../css/k/kji2bhbmy.css';
import '../../css/r/rqnq57ujo.css';
import '../../css/d/dq9b1qn9d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="tl26edbpj"/><path class="vt7otkb4d"/><circle class="kji2bhbmy"/><circle class="rqnq57ujo"/><path class="dq9b1qn9d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:baby" /></template>
