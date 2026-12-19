<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sg0d1gbeq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sg0d1gbeq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-split-up-round" /></template>
