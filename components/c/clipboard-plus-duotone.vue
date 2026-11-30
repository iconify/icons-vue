<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hcy6nbc6c.css';
import '../../css/t/to9rd8bqg.css';
import '../../css/f/f21qdeb7h.css';
import '../../css/i/ikiprn9sq.css';
import '../../css/j/jvcdxchcm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hcy6nbc6c"/><path class="to9rd8bqg"/><path class="to9rd8bqg"/><path class="f21qdeb7h"/><path class="ikiprn9sq"/><path class="jvcdxchcm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clipboard-plus-duotone" /></template>
