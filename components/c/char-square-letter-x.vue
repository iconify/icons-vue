<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ku8vd2fgi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ku8vd2fgi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-letter-x" /></template>
