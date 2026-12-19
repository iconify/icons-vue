<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xlv04wr1k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xlv04wr1k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-number-0" /></template>
