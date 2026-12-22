<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/t/tkih76bgk.css';
import '../../css/l/lgl8geypu.css';
import '../../css/a/aobt44f-f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="tkih76bgk"/><path class="lgl8geypu"/><path class="aobt44f-f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:voicemail" /></template>
