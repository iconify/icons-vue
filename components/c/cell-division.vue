<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/v6tk72bic.css';
import '../../css/m/m1is5jemp.css';
import '../../css/x/x45ounoqa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v6tk72bic"/><circle class="m1is5jemp"/><circle class="x45ounoqa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cell-division" /></template>
