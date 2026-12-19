<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dghc0nbte.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dghc0nbte"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:calendar-lock-corner" /></template>
