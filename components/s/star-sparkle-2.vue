<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xzo2hfboc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xzo2hfboc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:star-sparkle-2" /></template>
