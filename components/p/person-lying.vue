<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sory8rbxi.css';
import '../../css/g/g4osnobkt.css';
import '../../css/i/ilzch2bnz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="sory8rbxi"/><rect class="g4osnobkt"/><path class="ilzch2bnz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:person-lying" /></template>
