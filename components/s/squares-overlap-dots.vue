<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ch09t93bb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ch09t93bb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:squares-overlap-dots" /></template>
