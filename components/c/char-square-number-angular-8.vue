<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/whwgj7bnh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="whwgj7bnh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-number-angular-8" /></template>
