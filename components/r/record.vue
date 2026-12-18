<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j64d1hm9q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j64d1hm9q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:record" /></template>
