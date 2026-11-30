<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/w/w_x22ccyh.css';
import '../../css/d/d9qp1ybrp.css';
import '../../css/u/u_tfvfbkf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGgxpmPcxR" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="w_x22ccyh"/></mask><g mask="url(#SVGgxpmPcxR)"><path class="d9qp1ybrp"/><path class="u_tfvfbkf"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:inbox-filled" /></template>
