<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hxv3cabjh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hxv3cabjh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-letter-k" /></template>
