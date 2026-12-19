<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f2klc1bcl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f2klc1bcl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:book-open-3-text" /></template>
