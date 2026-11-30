<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/x28znfqmd.css';
import '../../css/s/sm55b-b9l.css';
import '../../css/k/k59xp_b2h.css';
import '../../css/v/vn17sbcdc.css';
import '../../css/v/vz43rbc3j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="x28znfqmd"/><path class="sm55b-b9l"/><path class="k59xp_b2h"/><path class="vn17sbcdc"/><path class="vz43rbc3j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:satellite" /></template>
