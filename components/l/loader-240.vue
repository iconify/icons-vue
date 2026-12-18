<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/luz0ez9zj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="luz0ez9zj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:loader-240" /></template>
