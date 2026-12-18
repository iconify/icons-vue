<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/n2kilfbcj.css';
import '../../css/t/tdky_qbva.css';
import '../../css/a/app-98a8t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="n2kilfbcj"/><circle class="tdky_qbva"/><path class="app-98a8t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cd-player" /></template>
