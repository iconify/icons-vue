<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/b/b_oy9obbq.css';
import '../../css/b/b_sw7pb6q.css';
import '../../css/f/foizgdb_w.css';
import '../../css/u/ujmuu3btx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="b_oy9obbq"/><path class="b_sw7pb6q"/></g><path class="foizgdb_w"/><path class="ujmuu3btx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:planet-duotone" /></template>
