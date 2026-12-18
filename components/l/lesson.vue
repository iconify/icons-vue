<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lrwj3hbyy.css';
import '../../css/o/otl60ic-p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="lrwj3hbyy"/><path class="otl60ic-p"/><line x1="3" x2="17" y1="17" y2="17"/><line x1="3" x2="11" y1="20.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:lesson" /></template>
