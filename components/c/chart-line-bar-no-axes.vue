<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c91pmzz8v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c91pmzz8v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-line-bar-no-axes" /></template>
