<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xodpr6oox.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xodpr6oox"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:play" /></template>
