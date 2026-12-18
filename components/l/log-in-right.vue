<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wt-u5bcou.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wt-u5bcou"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:log-in-right" /></template>
