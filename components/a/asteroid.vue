<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g9pue1b0t.css';
import '../../css/m/mptcvhd3f.css';
import '../../css/a/a-ev7fboi.css';
import '../../css/b/b4lmv8qeo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g9pue1b0t"/><circle class="mptcvhd3f"/><circle class="a-ev7fboi"/><circle class="b4lmv8qeo"/><line x1="17" x2="20.5" y1="7" y2="3.5"/><line x1="19.25" x2="21.25" y1="10.75" y2="8.75"/><line x1="13.25" x2="15.25" y1="4.75" y2="2.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:asteroid" /></template>
