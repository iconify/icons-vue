<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vulpdmj7j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vulpdmj7j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-letter-f" /></template>
