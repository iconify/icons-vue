<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r3o596bej.css';
import '../../css/q/qt-nyhbbi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r3o596bej"/><line x1="3" x2="21" y1="20.5" y2="20.5"/><line x1="9" x2="12" y1="9.5" y2="6.5"/><circle class="qt-nyhbbi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ground-station" /></template>
