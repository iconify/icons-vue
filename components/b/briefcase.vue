<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/z6soqjb4o.css';
import '../../css/h/hrwqdnb5i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="z6soqjb4o"/><path class="hrwqdnb5i"/><line x1="3" x2="21" y1="12.5" y2="12.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:briefcase" /></template>
