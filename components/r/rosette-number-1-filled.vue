<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j-dd_18eq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j-dd_18eq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:rosette-number-1-filled" /></template>
