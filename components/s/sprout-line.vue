<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dnco7ubyl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dnco7ubyl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sprout-line" /></template>
