<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/w/wu_0q3fju.css';
import '../../css/h/hokzxkbtp.css';
import '../../css/v/v9_ib7bpy.css';
import '../../css/s/seyjgb31m.css';
import '../../css/s/sj8voab0n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="wm-deco wu_0q3fju"/><path class="hokzxkbtp wm-deco"/><path class="v9_ib7bpy wm-k"/><path class="seyjgb31m wm-a"/><path class="sj8voab0n wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:taco-blueprint" /></template>
