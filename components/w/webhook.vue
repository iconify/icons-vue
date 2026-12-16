<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/t/ty--f3bfb.css';
import '../../css/i/igfr5rbcs.css';
import '../../css/f/f0jmpkb4z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="ty--f3bfb wm-shadow"/><path class="igfr5rbcs wm-shadow"/><path class="f0jmpkb4z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:webhook" /></template>
