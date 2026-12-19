<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gi85icbry.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gi85icbry"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shape-triangle-left" /></template>
