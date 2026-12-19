<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tmq0xv8un.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tmq0xv8un"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-check-big" /></template>
