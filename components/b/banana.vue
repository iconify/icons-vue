<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sytkix0qk.css';
import '../../css/g/g--07ubut.css';
import '../../css/t/trd0ljbdc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sytkix0qk wm-k"/><path class="g--07ubut wm-k"/><path class="trd0ljbdc wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:banana" /></template>
