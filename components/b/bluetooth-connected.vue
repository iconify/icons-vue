<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/c/cb2i62bdb.css';
import '../../css/y/yi5wrw43p.css';
import '../../css/z/zipn8_sob.css';
import '../../css/a/asm9gssit.css';
import '../../css/q/q6rnyyb3a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="cb2i62bdb wm-shadow"/><path class="wm-shadow yi5wrw43p"/><path class="zipn8_sob"/><path class="asm9gssit"/><path class="q6rnyyb3a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:bluetooth-connected" /></template>
