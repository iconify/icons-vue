<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/whikf88pr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="whikf88pr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-nightingale" /></template>
