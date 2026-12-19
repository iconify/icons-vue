<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rzjeq1b3u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rzjeq1b3u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-in-up-right" /></template>
