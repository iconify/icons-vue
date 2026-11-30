<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/h/h4ur6gb8c.css';
import '../../css/p/p0rrbmbkl.css';
import '../../css/f/f2j4vdbep.css';
import '../../css/s/sekj3oble.css';
import '../../css/g/gm31fdcmt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="h4ur6gb8c"/><path class="p0rrbmbkl"/><path class="f2j4vdbep"/><path class="sekj3oble"/><path class="gm31fdcmt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:scan-heart-duotone" /></template>
