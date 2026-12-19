<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s1siktbpr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s1siktbpr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-double-up-down" /></template>
