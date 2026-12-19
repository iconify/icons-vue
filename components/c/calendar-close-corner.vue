<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w4zf5juoo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w4zf5juoo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-close-corner" /></template>
