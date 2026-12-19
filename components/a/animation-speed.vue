<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gx-_jdb0e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gx-_jdb0e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:animation-speed" /></template>
