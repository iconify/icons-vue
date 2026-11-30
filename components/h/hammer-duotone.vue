<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fhhot_bbq.css';
import '../../css/l/lo4ocebfl.css';
import '../../css/u/u66t0dnuu.css';
import '../../css/k/ke2es4e8t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fhhot_bbq"/><path class="lo4ocebfl"/><path class="u66t0dnuu"/><path class="ke2es4e8t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hammer-duotone" /></template>
