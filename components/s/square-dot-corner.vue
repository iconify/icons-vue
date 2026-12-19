<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e4yq3cbsd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e4yq3cbsd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-dot-corner" /></template>
