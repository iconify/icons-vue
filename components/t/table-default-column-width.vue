<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c5w1b7yyt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c5w1b7yyt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-default-column-width" /></template>
