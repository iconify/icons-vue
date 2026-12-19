<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4giy5bta.css';
import '../../css/d/dxhf216bt.css';
import '../../css/t/t2mau4b5p.css';
import '../../css/b/btqmy897b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m4giy5bta"/><path class="dxhf216bt"/><path class="t2mau4b5p"/><path class="btqmy897b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:percentage-square" /></template>
