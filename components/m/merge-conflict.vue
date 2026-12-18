<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f2hyaab2l.css';
import '../../css/p/pmgxe6ilg.css';
import '../../css/v/vngs2ubgi.css';
import '../../css/o/on2z2q9bo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="f2hyaab2l"/><circle class="pmgxe6ilg"/><line x1="6.5" x2="6.5" y1="7.75" y2="21"/><path class="vngs2ubgi"/><line x1="17.5" x2="17.5" y1="14.75" y2="17"/><circle class="on2z2q9bo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:merge-conflict" /></template>
