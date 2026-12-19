<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e55kq6bby.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e55kq6bby"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:tv-3" /></template>
