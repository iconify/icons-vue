<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jsr1cqg-d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jsr1cqg-d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:filter-simple-plus" /></template>
