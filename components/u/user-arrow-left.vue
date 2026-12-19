<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p1c0-d4nu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p1c0-d4nu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:user-arrow-left" /></template>
