<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n5rsi5bck.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n5rsi5bck"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-number-angular-7" /></template>
