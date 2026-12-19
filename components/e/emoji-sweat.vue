<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yvy3_0t4i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yvy3_0t4i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:emoji-sweat" /></template>
