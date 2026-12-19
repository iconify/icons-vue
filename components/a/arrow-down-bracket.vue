<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r4qb1obln.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r4qb1obln"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-down-bracket" /></template>
