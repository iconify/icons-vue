<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/al8mucqsy.css';
import '../../css/s/sva8q7-hk.css';
import '../../css/y/yhudh1mhj.css';
import '../../css/o/os2sj81xa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="al8mucqsy"/><circle class="sva8q7-hk"/><line x1="10" x2="17.25" y1="6.5" y2="6.5"/><rect class="yhudh1mhj"/><circle class="os2sj81xa"/><line x1="10" x2="17.25" y1="17.5" y2="17.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:layout-cards" /></template>
