<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dkv48acbf.css';
import '../../css/b/bxta5ebsc.css';
import '../../css/j/jeaohcbcv.css';
import '../../css/r/r6wnw272x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="bxta5ebsc wm-k"/><path class="jeaohcbcv wm-a"/><path class="r6wnw272x wm-deco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-kawaii:hash" /></template>
