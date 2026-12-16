<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wd5r3abcx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wd5r3abcx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:amazon" /></template>
