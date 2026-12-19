<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lc75f9epf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lc75f9epf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:select-ai" /></template>
