<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d__7r-_cz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d__7r-_cz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-right-bar-4" /></template>
