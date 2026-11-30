<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/p/pzhuvqbsg.css';
import '../../css/l/lvqy_tirn.css';
import '../../css/u/ud3t81vzy.css';
import '../../css/d/djvn2lbsp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGyRk6reWB" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="pzhuvqbsg"/><path class="lvqy_tirn"/></mask><g mask="url(#SVGyRk6reWB)"><path class="ud3t81vzy"/><path class="djvn2lbsp"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:octagon-alert-filled" /></template>
