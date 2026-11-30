<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/n/na-4yzbqb.css';
import '../../css/o/orijt-b6y.css';
import '../../css/j/jcbc7rpks.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGuqGDqePY" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="na-4yzbqb"/></mask><g mask="url(#SVGuqGDqePY)"><path class="orijt-b6y"/><path class="jcbc7rpks"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:message-circle-heart-filled" /></template>
