<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/k/kty2sccoi.css';
import '../../css/o/ookb_msmz.css';
import '../../css/o/orijt-b6y.css';
import '../../css/j/jcbc7rpks.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGkRT8IsPI" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="kty2sccoi"/><path class="ookb_msmz"/></mask><g mask="url(#SVGkRT8IsPI)"><path class="orijt-b6y"/><path class="jcbc7rpks"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:message-reply-filled" /></template>
