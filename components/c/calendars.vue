<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/y4541dbkz.css';
import '../../css/b/bagxeebke.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="y4541dbkz"/><line x1="3" x2="17" y1="12.5" y2="12.5"/><line x1="7" x2="7" y1="7" y2="10"/><line x1="13" x2="13" y1="7" y2="10"/><path class="bagxeebke"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:calendars" /></template>
