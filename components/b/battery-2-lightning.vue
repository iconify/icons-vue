<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lfmc6-bst.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lfmc6-bst"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:battery-2-lightning" /></template>
