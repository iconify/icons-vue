<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/b/bc8ka3m9m.css';
import '../../css/i/isz5v1bsy.css';
import '../../css/g/g77gbabdu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGktuOccpH" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="bc8ka3m9m"/></mask><g mask="url(#SVGktuOccpH)"><path class="isz5v1bsy"/><path class="g77gbabdu"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:toggle-on-filled" /></template>
