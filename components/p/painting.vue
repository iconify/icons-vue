<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zg5sog8ea.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zg5sog8ea"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:painting" /></template>
