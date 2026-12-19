<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r9e0ocbat.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r9e0ocbat"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:timer" /></template>
