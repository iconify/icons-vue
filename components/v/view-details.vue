<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bt1fb2b-p.css';
import '../../css/l/ls5jzjbsw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="bt1fb2b-p"/><rect class="ls5jzjbsw"/><line x1="13.5" x2="21" y1="4.75" y2="4.75"/><line x1="13.5" x2="18" y1="8.25" y2="8.25"/><line x1="13.5" x2="21" y1="15.75" y2="15.75"/><line x1="13.5" x2="18" y1="19.25" y2="19.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:view-details" /></template>
