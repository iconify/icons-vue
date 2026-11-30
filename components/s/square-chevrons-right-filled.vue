<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/g/g859iyeon.css';
import '../../css/p/p0woh-bwx.css';
import '../../css/m/m0w9ellyr.css';
import '../../css/i/irrffbcbq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGuUvTXdwr" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="g859iyeon"/><path class="p0woh-bwx"/></mask><g mask="url(#SVGuUvTXdwr)"><path class="m0w9ellyr"/><path class="irrffbcbq"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:square-chevrons-right-filled" /></template>
