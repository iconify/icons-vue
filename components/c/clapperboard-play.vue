<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p9mrrwbkc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p9mrrwbkc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:clapperboard-play" /></template>
