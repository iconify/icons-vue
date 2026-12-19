<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m3i9crb0v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m3i9crb0v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-corner-u-up-left" /></template>
