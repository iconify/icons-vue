<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/t/twybrn3tn.css';
import '../../css/f/fm8rfubsf.css';
import '../../css/r/rc-f9_wgk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="twybrn3tn"/><path class="fm8rfubsf"/><path class="rc-f9_wgk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:file-stack-duotone" /></template>
