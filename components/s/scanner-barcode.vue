<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hefvfybvz.css';
import '../../css/m/mpe9qrbmi.css';
import '../../css/e/e429pbbec.css';
import '../../css/w/wzd57zbqm.css';
import '../../css/f/fq6jgdccl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hefvfybvz"/><path class="mpe9qrbmi"/><path class="e429pbbec"/><path class="wzd57zbqm"/><path class="fq6jgdccl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:scanner-barcode" /></template>
