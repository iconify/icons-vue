<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/w/w33-3qb-v.css';
import '../../css/n/ntc7-qbdw.css';
import '../../css/o/oosk63j6m.css';
import '../../css/r/rsz0qg1fl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGdDkAdcTO" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="w33-3qb-v"/></mask><g mask="url(#SVGdDkAdcTO)"><path class="ntc7-qbdw"/><path class="oosk63j6m"/></g><path class="rsz0qg1fl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:home-filled" /></template>
