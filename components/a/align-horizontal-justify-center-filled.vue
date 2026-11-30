<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rp5wolgug.css';
import '../../css/b/b2s1_ti_v.css';
import '../../css/b/b3ltdsnmg.css';
import '../../css/d/dxymttntu.css';
import '../../css/x/x64w0obso.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rp5wolgug"/><path class="b2s1_ti_v"/><path class="b3ltdsnmg"/><path class="dxymttntu"/><path class="x64w0obso"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:align-horizontal-justify-center-filled" /></template>
