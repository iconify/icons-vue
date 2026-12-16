<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/p/pgv5of25n.css';
import '../../css/h/h68ikib2q.css';
import '../../css/a/afii9acul.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="pgv5of25n wm-shadow"/><path class="h68ikib2q wm-shadow"/><path class="afii9acul"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:signal-zero" /></template>
