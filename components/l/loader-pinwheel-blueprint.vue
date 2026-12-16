<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/a/a9_674gow.css';
import '../../css/o/o7-ag87sb.css';
import '../../css/w/wpev5khgp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="a9_674gow wm-deco"/><path class="o7-ag87sb wm-deco"/><path class="wpev5khgp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:loader-pinwheel-blueprint" /></template>
