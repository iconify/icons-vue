<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zsccjlmeh.css';
import '../../css/m/mw0y2ebsj.css';
import '../../css/h/hj3gyvb8c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zsccjlmeh"/><path class="mw0y2ebsj"/><line x1="12" x2="12" y1="12.75" y2="3.5"/><path class="hj3gyvb8c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:extrude" /></template>
