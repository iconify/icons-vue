<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/feawvoh-l.css';
import '../../css/j/je-w6gsgh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="feawvoh-l wm-a"/><path class="je-w6gsgh wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:pilcrow" /></template>
