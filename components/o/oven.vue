<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/g/gb09mwu8l.css';
import '../../css/z/zy32v-e3p.css';
import '../../css/s/socehpbox.css';
import '../../css/x/xbbf9ab5n.css';
import '../../css/o/oy2vvob2f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="gb09mwu8l wm-shadow"/><path class="wm-shadow zy32v-e3p"/><path class="socehpbox"/><path class="xbbf9ab5n"/><path class="oy2vvob2f wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:oven" /></template>
