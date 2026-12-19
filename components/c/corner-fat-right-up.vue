<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yrd3dd15l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yrd3dd15l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:corner-fat-right-up" /></template>
