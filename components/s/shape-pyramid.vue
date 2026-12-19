<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uk_3u8b2a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uk_3u8b2a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-pyramid" /></template>
