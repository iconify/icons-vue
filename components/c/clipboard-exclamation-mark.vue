<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u88x4xoak.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u88x4xoak"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:clipboard-exclamation-mark" /></template>
