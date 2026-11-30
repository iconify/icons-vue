<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/j/junpm_cln.css';
import '../../css/t/twhs3hb4i.css';
import '../../css/w/wyt-sl71g.css';
import '../../css/e/e1tklbcky.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGnLOkjcQU" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="junpm_cln"/></mask><g mask="url(#SVGnLOkjcQU)"><path class="twhs3hb4i"/><path class="wyt-sl71g"/></g><path class="e1tklbcky"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:playing-cards-filled" /></template>
