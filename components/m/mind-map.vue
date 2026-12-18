<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/ppcxltbrf.css';
import '../../css/l/l25de0sbw.css';
import '../../css/x/x2jqf3b-a.css';
import '../../css/z/zotz8ybro.css';
import '../../css/s/s2gpk1b9p.css';
import '../../css/l/liuofmb2c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ppcxltbrf"/><rect class="l25de0sbw"/><rect class="x2jqf3b-a"/><rect class="zotz8ybro"/><rect class="s2gpk1b9p"/><path class="liuofmb2c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:mind-map" /></template>
