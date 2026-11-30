<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/l/l5mco6bvl.css';
import '../../css/c/cet8nm-sg.css';
import '../../css/x/xly85_bbb.css';
import '../../css/b/beu8enohc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVG8foKGP4d" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="l5mco6bvl"/></mask><g mask="url(#SVG8foKGP4d)"><path class="cet8nm-sg"/><path class="xly85_bbb"/></g><path class="beu8enohc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:vote-filled" /></template>
