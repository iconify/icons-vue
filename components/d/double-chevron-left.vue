<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pt5m-8bgg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pt5m-8bgg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:double-chevron-left" /></template>
