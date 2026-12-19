<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j90jx6b6a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j90jx6b6a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sort-arrow-up-z-a" /></template>
