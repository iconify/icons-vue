<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/n/ns9xq5ies.css';
import '../../css/u/uby6-4oei.css';
import '../../css/d/d781l00kj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGNAtjHcHP" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="ns9xq5ies"/></mask><g mask="url(#SVGNAtjHcHP)"><path class="uby6-4oei"/><path class="d781l00kj"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:thumbs-down-filled" /></template>
