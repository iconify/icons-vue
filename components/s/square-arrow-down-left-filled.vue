<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/c/c04c2iefl.css';
import '../../css/e/e1kyxsbqp.css';
import '../../css/m/m0w9ellyr.css';
import '../../css/i/irrffbcbq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGHURewUoj" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="c04c2iefl"/><path class="e1kyxsbqp"/></mask><g mask="url(#SVGHURewUoj)"><path class="m0w9ellyr"/><path class="irrffbcbq"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:square-arrow-down-left-filled" /></template>
