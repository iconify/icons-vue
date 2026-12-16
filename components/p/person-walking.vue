<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/j/j0iqdwlke.css';
import '../../css/l/lpigl5brg.css';
import '../../css/f/f_epjrybh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="j0iqdwlke wm-shadow"/><path class="lpigl5brg wm-shadow"/><path class="f_epjrybh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:person-walking" /></template>
