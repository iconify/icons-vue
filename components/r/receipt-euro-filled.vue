<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/b/bawo0tbfv.css';
import '../../css/u/uylxc2ban.css';
import '../../css/u/utm_nybnz.css';
import '../../css/k/kgj-2cc9w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVG5BmVUaxp" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="bawo0tbfv"/><path class="uylxc2ban"/></mask><g mask="url(#SVG5BmVUaxp)"><path class="utm_nybnz"/><path class="kgj-2cc9w"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:receipt-euro-filled" /></template>
