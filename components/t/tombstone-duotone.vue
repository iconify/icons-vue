<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/ki7a-8bla.css';
import '../../css/a/am5b7lb1c.css';
import '../../css/q/q_w5jbcdp.css';
import '../../css/o/oqfv9rb9x.css';
import '../../css/i/ikiprn9sq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ki7a-8bla"/><path class="am5b7lb1c"/><path class="q_w5jbcdp"/><path class="oqfv9rb9x"/><path class="ikiprn9sq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:tombstone-duotone" /></template>
