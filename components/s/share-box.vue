<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tyt_8rbjn.css';
import '../../css/b/b_kgmabli.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tyt_8rbjn"/><line x1="12" x2="12" y1="3.5" y2="14.5"/><path class="b_kgmabli"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:share-box" /></template>
