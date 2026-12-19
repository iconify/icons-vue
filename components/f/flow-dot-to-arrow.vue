<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u-mr0dbdd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u-mr0dbdd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flow-dot-to-arrow" /></template>
