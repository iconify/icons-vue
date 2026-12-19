<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y3sl583zm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y3sl583zm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:max-mode" /></template>
