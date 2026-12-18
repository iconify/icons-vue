<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u9yer5b5v.css';
import '../../css/m/m-5v4csny.css';
import '../../css/l/lhus_vb3v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="u9yer5b5v"/><rect class="m-5v4csny"/><path class="lhus_vb3v"/><line x1="16" x2="19" y1="12" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:smart-glasses" /></template>
