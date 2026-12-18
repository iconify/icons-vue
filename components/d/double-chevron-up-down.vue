<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w84x6zbgd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w84x6zbgd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:double-chevron-up-down" /></template>
