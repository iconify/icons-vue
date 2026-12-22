<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/w/wyb88thfh.css';
import '../../css/a/a6rbs2b5e.css';
import '../../css/w/wtcsu2bhr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="wyb88thfh"/><path class="a6rbs2b5e"/><path class="wtcsu2bhr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:ice-cream-cone" /></template>
