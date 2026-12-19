<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fng6irbns.css';
import '../../css/w/w2zzce2si.css';
import '../../css/k/kjbehjj8e.css';
import '../../css/f/ft5dv1b6b.css';
import '../../css/o/oevewegdi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<mask id="SVGZh7hldaj" width="24" height="24" x="0" y="0" maskUnits="userSpaceOnUse"><rect class="fng6irbns"/><path class="w2zzce2si"/><path class="kjbehjj8e"/></mask><g mask="url(#SVGZh7hldaj)" class="ft5dv1b6b"><path class="oevewegdi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:database-bold" /></template>
