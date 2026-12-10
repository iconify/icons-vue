<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f2d4fwn8q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="f2d4fwn8q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:database-x-fill" /></template>
