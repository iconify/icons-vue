<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lrge87usc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lrge87usc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-number-8" /></template>
