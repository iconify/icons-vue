<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/i/in1hu37io.css';
import '../../css/b/b61qlwxgh.css';
import '../../css/a/aav2kvbjm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="in1hu37io wm-shadow"/><path class="b61qlwxgh wm-shadow"/><path class="aav2kvbjm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:scan-line" /></template>
