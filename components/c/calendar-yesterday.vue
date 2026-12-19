<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/inxg9z1if.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="inxg9z1if"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-yesterday" /></template>
