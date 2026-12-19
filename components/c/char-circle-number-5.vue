<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ezpwqob7g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ezpwqob7g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-number-5" /></template>
