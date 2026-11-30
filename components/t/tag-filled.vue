<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/r/rw1ll5b2g.css';
import '../../css/t/tf_zgri3o.css';
import '../../css/t/th9ncey-d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGyEFBUbNP" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="rw1ll5b2g"/></mask><g mask="url(#SVGyEFBUbNP)"><path class="tf_zgri3o"/><path class="th9ncey-d"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:tag-filled" /></template>
