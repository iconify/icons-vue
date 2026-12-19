<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j38m0-5ct.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j38m0-5ct"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:emoji-angry" /></template>
