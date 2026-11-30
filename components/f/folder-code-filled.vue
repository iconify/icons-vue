<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/z/z65bc0b1c.css';
import '../../css/e/e_x0u-b9k.css';
import '../../css/u/uhhjqob-p.css';
import '../../css/t/t_hl83buc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGQOMwDbzm" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="z65bc0b1c"/><path class="e_x0u-b9k"/></mask><g mask="url(#SVGQOMwDbzm)"><path class="uhhjqob-p"/><path class="t_hl83buc"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:folder-code-filled" /></template>
