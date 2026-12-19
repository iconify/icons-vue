<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rfrwx1bqo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rfrwx1bqo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-letter-p" /></template>
