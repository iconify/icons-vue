<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/m/m-b_c9blf.css';
import '../../css/o/ohjvw6bdq.css';
import '../../css/r/r3ftx3brc.css';
import '../../css/u/um3wbxkhb.css';
import '../../css/u/uhxmdz5yj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="m-b_c9blf"/><path class="ohjvw6bdq"/><path class="r3ftx3brc"/><path class="um3wbxkhb"/><path class="uhxmdz5yj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:screw-duotone" /></template>
