<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/m/moyyb3b3i.css';
import '../../css/r/radwjzd5a.css';
import '../../css/i/izclftb0c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="moyyb3b3i"/><path class="radwjzd5a"/><path class="izclftb0c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:message-circle-code" /></template>
