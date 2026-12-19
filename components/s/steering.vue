<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ah-_21bqz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ah-_21bqz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:steering" /></template>
