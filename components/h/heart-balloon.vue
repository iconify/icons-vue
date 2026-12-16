<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/whr7qnb5f.css';
import '../../css/t/t11gdq5iw.css';
import '../../css/c/c8x18gbmy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="whr7qnb5f wm-k"/><path class="t11gdq5iw wm-k"/><path class="c8x18gbmy wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:heart-balloon" /></template>
