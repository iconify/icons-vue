<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f5z6cnbrn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f5z6cnbrn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:heart-off" /></template>
