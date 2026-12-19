<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tuhw6tzxn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tuhw6tzxn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-number-8" /></template>
