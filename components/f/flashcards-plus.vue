<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rfie_2ocv.css';
import '../../css/s/sumc_lb5n.css';
import '../../css/a/a4kiavben.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rfie_2ocv"/><path class="sumc_lb5n"/><line x1="6.5" x2="11" y1="11.5" y2="11.5"/><path class="a4kiavben"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:flashcards-plus" /></template>
