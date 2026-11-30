<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/n/np7mm-vyb.css';
import '../../css/s/s-6wk4bpg.css';
import '../../css/p/pwffmtb4e.css';
import '../../css/k/kdhzq9elx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGsUt4fbYK" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="np7mm-vyb"/><path class="s-6wk4bpg"/></mask><g mask="url(#SVGsUt4fbYK)"><path class="pwffmtb4e"/><path class="kdhzq9elx"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:folder-root-filled" /></template>
