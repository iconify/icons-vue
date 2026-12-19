<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ie89byepj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ie89byepj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-down-up" /></template>
