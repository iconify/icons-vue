<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gqj24dfxy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gqj24dfxy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-letter-n" /></template>
