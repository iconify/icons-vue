<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/p/p_zhnmbtw.css';
import '../../css/l/lepej5b6x.css';
import '../../css/o/ojh2hyp8t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="p_zhnmbtw wm-shadow"/><path class="lepej5b6x wm-shadow"/><path class="ojh2hyp8t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:list-collapse" /></template>
