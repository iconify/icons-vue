<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j5ckvob2q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j5ckvob2q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:call" /></template>
