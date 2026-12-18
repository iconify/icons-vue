<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nau537u0o.css';
import '../../css/a/ap3ez_b5f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="nau537u0o"/><line x1="9.5" x2="9.5" y1="7.5" y2="2.75"/><line x1="14.5" x2="14.5" y1="7.5" y2="5.5"/><line x1="9.5" x2="14.5" y1="11" y2="11"/><line x1="9.5" x2="14.5" y1="14.5" y2="14.5"/><line x1="9.5" x2="14.5" y1="18" y2="18"/><path class="ap3ez_b5f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:walkie-talkie" /></template>
