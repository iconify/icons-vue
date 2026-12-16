<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/j/jlvwmsh4c.css';
import '../../css/v/v8o7sffoa.css';
import '../../css/z/zvx8lwbrt.css';
import '../../css/q/q2le8fy7h.css';
import '../../css/e/e8l8y5bzl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="jlvwmsh4c wm-deco"/><path class="v8o7sffoa wm-deco"/><path class="wm-k zvx8lwbrt"/><path class="q2le8fy7h wm-k"/><path class="e8l8y5bzl wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hand-metal-blueprint" /></template>
