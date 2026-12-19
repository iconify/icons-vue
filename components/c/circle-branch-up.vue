<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tl18vzb7a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tl18vzb7a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-branch-up" /></template>
