<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jeq3xpbkn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jeq3xpbkn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:expand-diagonal-dot" /></template>
