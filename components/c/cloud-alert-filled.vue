<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/h/h3ntctb_r.css';
import '../../css/b/bcq2mt3-h.css';
import '../../css/y/y8m2fyrdd.css';
import '../../css/y/y7llbzlwt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGXDdfCmjw" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="h3ntctb_r"/></mask><g mask="url(#SVGXDdfCmjw)"><path class="bcq2mt3-h"/></g><path class="y8m2fyrdd"/><path class="y7llbzlwt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cloud-alert-filled" /></template>
