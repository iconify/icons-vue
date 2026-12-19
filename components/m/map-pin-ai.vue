<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/ql9a4abyx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ql9a4abyx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:map-pin-ai" /></template>
