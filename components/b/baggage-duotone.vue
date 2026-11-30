<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w9fffmbia.css';
import '../../css/g/gyrh34b9h.css';
import '../../css/i/iubpqrbye.css';
import '../../css/z/zg1it3j5p.css';
import '../../css/g/g1fnoac-l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="w9fffmbia"/><path class="gyrh34b9h"/><path class="iubpqrbye"/><path class="zg1it3j5p"/><path class="g1fnoac-l"/><path class="w9fffmbia"/><path class="gyrh34b9h"/><path class="iubpqrbye"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:baggage-duotone" /></template>
