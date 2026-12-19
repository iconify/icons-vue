<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yjgohhf1s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yjgohhf1s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-hurricane" /></template>
