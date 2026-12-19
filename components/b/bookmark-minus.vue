<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xvo-cmpyq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xvo-cmpyq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bookmark-minus" /></template>
