<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/m/mfdcuccki.css';
import '../../css/i/iwlotjb8n.css';
import '../../css/g/gzu2j9bme.css';
import '../../css/l/lamssnihi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGMRZB4DMe" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="mfdcuccki"/><path class="iwlotjb8n"/></mask><g mask="url(#SVGMRZB4DMe)"><path class="gzu2j9bme"/><path class="lamssnihi"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:octagon-pause-filled" /></template>
