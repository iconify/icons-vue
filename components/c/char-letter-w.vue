<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bdwu7sbxx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bdwu7sbxx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-letter-w" /></template>
