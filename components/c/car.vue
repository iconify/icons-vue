<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/i043-pphh.css';
import '../../css/t/ty-eesixe.css';
import '../../css/k/kdybz_aht.css';
import '../../css/a/aa258ussr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="i043-pphh"/><path class="ty-eesixe"/><path class="kdybz_aht"/><path class="aa258ussr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:car" /></template>
