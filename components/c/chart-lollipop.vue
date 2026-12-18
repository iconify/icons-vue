<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cw36_6mco.css';
import '../../css/p/pt_0s3b1d.css';
import '../../css/c/c-m9r877m.css';
import '../../css/c/c5dj7kbpx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cw36_6mco"/><line x1="8" x2="8" y1="20.5" y2="13.75"/><circle class="pt_0s3b1d"/><line x1="13" x2="13" y1="20.5" y2="8.75"/><circle class="c-m9r877m"/><line x1="18" x2="18" y1="20.5" y2="11.75"/><circle class="c5dj7kbpx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-lollipop" /></template>
