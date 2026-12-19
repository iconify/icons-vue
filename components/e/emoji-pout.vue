<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zc49mnb4j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zc49mnb4j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:emoji-pout" /></template>
