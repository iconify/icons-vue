<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yfbijccnu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yfbijccnu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:emoji-smiley" /></template>
