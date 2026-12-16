<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/d/du7yqobhc.css';
import '../../css/q/qkubsrbgq.css';
import '../../css/j/jus5sgc3w.css';
import '../../css/b/bmgn6db5t.css';
import '../../css/y/yd-cpybts.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="du7yqobhc wm-deco"/><path class="qkubsrbgq wm-k"/><path class="jus5sgc3w wm-k"/><path class="bmgn6db5t wm-k"/><path class="wm-a yd-cpybts"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:lasso-blueprint" /></template>
