<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yuv08-baz.css';
import '../../css/a/azpvbcbbw.css';
import '../../css/p/pcomsmx7d.css';
import '../../css/v/v8sy-w-8a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="yuv08-baz"/><circle class="azpvbcbbw"/><rect class="pcomsmx7d"/><rect class="v8sy-w-8a"/><line x1="14.25" x2="15.5" y1="4.25" y2="4.25"/><line x1="19.75" x2="19.75" y1="8.5" y2="9.75"/><line x1="4.25" x2="4.25" y1="14.25" y2="15.5"/><line x1="8.5" x2="9.75" y1="19.75" y2="19.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:object-ungroup" /></template>
