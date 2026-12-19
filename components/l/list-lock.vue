<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/ddbjw4bxx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ddbjw4bxx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:list-lock" /></template>
