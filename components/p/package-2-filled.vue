<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/h/hnk6tlbyl.css';
import '../../css/p/psrj7np1j.css';
import '../../css/d/dn1grjbur.css';
import '../../css/f/f3pjwobct.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGNERTOcut" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="hnk6tlbyl"/><path class="psrj7np1j"/></mask><g mask="url(#SVGNERTOcut)"><path class="dn1grjbur"/><path class="f3pjwobct"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:package-2-filled" /></template>
