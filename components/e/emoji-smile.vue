<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr6tj6bwc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zr6tj6bwc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:emoji-smile" /></template>
