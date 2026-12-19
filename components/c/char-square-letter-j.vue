<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lj2qmyb3q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lj2qmyb3q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-letter-j" /></template>
