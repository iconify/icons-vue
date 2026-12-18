<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fqh981f4q.css';
import '../../css/w/wvcrffbdo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fqh981f4q"/><line x1="4.5" x2="10.5" y1="15" y2="15"/><path class="wvcrffbdo"/><line x1="16" x2="20" y1="17" y2="17"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:small-caps" /></template>
