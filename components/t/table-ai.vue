<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qe600j7sd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qe600j7sd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-ai" /></template>
