<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/g4ylxhs_s.css';
import '../../css/r/rnxn9db_o.css';
import '../../css/b/boz1ay-3b.css';
import '../../css/q/q8f-5wbai.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="g4ylxhs_s"/><path class="rnxn9db_o"/><path class="boz1ay-3b"/><path class="q8f-5wbai"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:file-audio-duotone" /></template>
